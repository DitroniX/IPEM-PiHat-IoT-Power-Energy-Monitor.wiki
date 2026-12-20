# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/IPEM-Pi-PiHat-1.2503.103-Schematic) provide the component-level wiring.

## IPEM PiHat — full — 1.2604.104

<a href="https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM PiHat — full — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2.png" alt="IPEM PiHat — full board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- External Pi-compatible host; no fitted ESP32.
- PCA9671 also controls meter, relays, and LEDs.
- Host / external supply → NCP167 → 3.3 V.

Schematic source: **IPEM Raspberry Pi PiHat ATM90E36 1.2604.104.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 206 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| JP6 | PINHD-1X4R | 1 | I²C devices |
| C17 | 100n 100V | 1 | Supporting circuitry and interconnect |
| S1 | TS36CA | 1 | I²C devices |
| U6 | 24C64BN | 1 | I²C devices |
| C14 | 100n 100V | 1 | Supporting circuitry and interconnect |
| R123 | 100K | 1 | SPI, radio, and storage |
| R122 | 1K0 | 1 | SPI, radio, and storage |
| CF1 | TP | 1 | SPI, radio, and storage |
| CF2 | TP | 1 | SPI, radio, and storage |
| ZX3 | TP | 1 | SPI, radio, and storage |
| WO | TP | 1 | SPI, radio, and storage |
| J101 | PAD-SJ2W-CLOSED | 1 | Supporting circuitry and interconnect |
| J100 | PAD-SJ2W-CLOSED | 1 | Supporting circuitry and interconnect |
| I1N | TP | 1 | SPI, radio, and storage |
| I1P | TP | 1 | SPI, radio, and storage |
| CT1(A) | PJ321 | 1 | Supporting circuitry and interconnect |
| R102 | 2R4 | 1 | Supporting circuitry and interconnect |
| R101 | 2R4 | 1 | Supporting circuitry and interconnect |
| C103 | 18n | 1 | SPI, radio, and storage |
| C104 | 18n | 1 | SPI, radio, and storage |
| R108 | 1K0 | 1 | SPI, radio, and storage |
| R109 | 1K0 | 1 | SPI, radio, and storage |
| CT2(B) | PJ321 | 1 | Supporting circuitry and interconnect |
| R114 | 2R4 | 1 | Supporting circuitry and interconnect |
| R110 | 2R4 | 1 | Supporting circuitry and interconnect |
| C110 | 18n | 1 | SPI, radio, and storage |
| C111 | 18n | 1 | SPI, radio, and storage |
| R118 | 1K0 | 1 | SPI, radio, and storage |
| R120 | 1K0 | 1 | SPI, radio, and storage |
| CT3(C) | PJ321 | 1 | Supporting circuitry and interconnect |
| R128 | 2R4 | 1 | Supporting circuitry and interconnect |
| R126 | 2R4 | 1 | Supporting circuitry and interconnect |
| C115 | 18n | 1 | SPI, radio, and storage |
| C116 | 18n | 1 | SPI, radio, and storage |
| R125 | 1K0 | 1 | SPI, radio, and storage |
| R127 | 1K0 | 1 | SPI, radio, and storage |
| CT4(N) | PJ321 | 1 | Supporting circuitry and interconnect |
| R137 | 2R4 | 1 | Supporting circuitry and interconnect |
| R135 | 2R4 | 1 | Supporting circuitry and interconnect |
| C119 | 18n | 1 | SPI, radio, and storage |
| C120 | 18n | 1 | SPI, radio, and storage |
| R131 | 1K0 | 1 | SPI, radio, and storage |
| R134 | 1K0 | 1 | SPI, radio, and storage |
| C10 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C9 | 100n 100V | 1 | Supporting circuitry and interconnect |
| U2 | ATM90E36A-AU | 1 | SPI, radio, and storage |
| X1 | 16.384MHz | 1 | SPI, radio, and storage |
| C6 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C7 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C5 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C8 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C4 | 100n 100V | 1 | SPI, radio, and storage |
| JP3 | 2P | 1 | Supporting circuitry and interconnect |
| JP4 | 2P | 1 | Supporting circuitry and interconnect |
| JP5 | 2P | 1 | Supporting circuitry and interconnect |
| JP7 | 2P | 1 | Supporting circuitry and interconnect |
| I2N | TP | 1 | SPI, radio, and storage |
| I2P | TP | 1 | SPI, radio, and storage |
| I3N | TP | 1 | SPI, radio, and storage |
| I3P | TP | 1 | SPI, radio, and storage |
| I4N | TP | 1 | SPI, radio, and storage |
| I4P | TP | 1 | SPI, radio, and storage |
| R111 | 1K0 | 1 | SPI, radio, and storage |
| R115 | 1K0 | 1 | SPI, radio, and storage |
| R116 | 100K | 1 | SPI, radio, and storage |
| R112 | 100K | 1 | SPI, radio, and storage |
| C106 | 18n | 1 | SPI, radio, and storage |
| C105 | 18n | 1 | SPI, radio, and storage |
| C109 | 18n | 1 | SPI, radio, and storage |
| C108 | 18n | 1 | SPI, radio, and storage |
| C114 | 18n | 1 | SPI, radio, and storage |
| C113 | 18n | 1 | SPI, radio, and storage |
| R14 | GND | 1 | Supporting circuitry and interconnect |
| D5 | Red | 1 | Supporting circuitry and interconnect |
| D6 | Green | 1 | Supporting circuitry and interconnect |
| D7 | Blue | 1 | Supporting circuitry and interconnect |
| D8 | Yellow | 1 | Supporting circuitry and interconnect |
| CF3 | TP | 1 | SPI, radio, and storage |
| CF4 | TP | 1 | SPI, radio, and storage |
| ZX2 | TP | 1 | SPI, radio, and storage |
| ZX1 | TP | 1 | SPI, radio, and storage |
| IRQ2 | TP | 1 | SPI, radio, and storage |
| IRQ1 | TP | 1 | SPI, radio, and storage |
| VP3 | TP | 1 | SPI, radio, and storage |
| VP2 | TP | 1 | SPI, radio, and storage |
| VP1 | TP | 1 | SPI, radio, and storage |
| RST | TP | 1 | SPI, radio, and storage |
| PCB1 | Pi Header | 1 | I²C devices |
| R113 | 1K0 | 1 | SPI, radio, and storage |
| R117 | 1K0 | 1 | SPI, radio, and storage |
| R124 | 1K0 | 1 | SPI, radio, and storage |
| C1 | 100n 100V | 1 | I²C devices |
| R13 | 5K1 | 1 | SPI, radio, and storage |
| R9 | 5K1 | 1 | I²C devices |
| R18 | 5K1 | 1 | I²C devices |
| R19 | 5K1 | 1 | I²C devices |
| R12 | 5K1 | 1 | SPI, radio, and storage |
| R22 | 5K1 | 1 | SPI, radio, and storage |
| R20 | 5K1 | 1 | SPI, radio, and storage |
| R21 | 5K1 | 1 | SPI, radio, and storage |
| RL1 | G6K-2F-Y 5V | 1 | GPIO, analogue, and local control |
| JP1 | PINHD-1X3R | 1 | Supporting circuitry and interconnect |
| D9 | Red | 1 | Supporting circuitry and interconnect |
| R105 | 5K1 | 1 | I²C devices |
| U3 | MCP4728 | 1 | I²C devices |
| C13 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| SJ105 | PAD-SJ2W | 1 | I²C devices |
| Q1 | MMUN2211LT1G | 1 | GPIO, analogue, and local control |
| A | TP | 1 | I²C devices |
| B | TP | 1 | I²C devices |
| C | TP | 1 | I²C devices |
| D | TP | 1 | I²C devices |
| J3 | JST6W | 1 | I²C devices |
| C12 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C11 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| R/!B | TP | 1 | I²C devices |
| C121 | DNP | 1 | Supporting circuitry and interconnect |
| R136 | DNP | 1 | Supporting circuitry and interconnect |
| R15 | 5K1 | 1 | GPIO, analogue, and local control |
| SJ104 | PAD-SJ1W | 1 | GPIO, analogue, and local control |
| U1 | ADS1115 | 1 | I²C devices |
| C3 | 100n 100V | 1 | Supporting circuitry and interconnect |
| ADC0 | TP | 1 | I²C devices |
| ADC1 | TP | 1 | I²C devices |
| ADC2 | TP | 1 | I²C devices |
| ADC3 | TP | 1 | I²C devices |
| RDY | TP | 1 | I²C devices |
| RL2 | G6K-2F-Y 5V | 1 | GPIO, analogue, and local control |
| JP2 | PINHD-1X3R | 1 | Supporting circuitry and interconnect |
| D10 | Red | 1 | Supporting circuitry and interconnect |
| R106 | 5K1 | 1 | I²C devices |
| TB1 | 10A-TB4 | 1 | Supporting circuitry and interconnect |
| J2 | JST6W | 1 | I²C devices |
| R5 | 5K1 | 1 | SPI, radio, and storage |
| R6 | 5K1 | 1 | SPI, radio, and storage |
| R7 | 5K1 | 1 | SPI, radio, and storage |
| R8 | 5K1 | 1 | SPI, radio, and storage |
| U5 | TMP102 | 1 | I²C devices |
| C16 | 100n 100V | 1 | Supporting circuitry and interconnect |
| D1 | Red | 1 | Supporting circuitry and interconnect |
| R2 | 5K1 | 1 | Supporting circuitry and interconnect |
| SJ102 | PAD-SJ1W | 1 | Supporting circuitry and interconnect |
| U4 | PCA9671 | 1 | I²C devices |
| SW8 | DIP04 | 1 | I²C devices |
| SW5 | DIP04 | 1 | I²C devices |
| SW2 | DIP04 | 1 | I²C devices |
| SW6 | DIP06 | 1 | SPI, radio, and storage |
| SW3 | DIP04 | 1 | SPI, radio, and storage |
| R11 | 5K1 | 1 | Supporting circuitry and interconnect |
| R10 | 5K1 | 1 | Supporting circuitry and interconnect |
| U101 | NCP167BMX330 | 1 | Supply and power distribution |
| C122 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C123 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C124 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| D2 | Blue | 1 | Supporting circuitry and interconnect |
| D4 | Red | 1 | Supporting circuitry and interconnect |
| D3 | Green | 1 | Supporting circuitry and interconnect |
| R3 | 5K1 | 1 | I²C devices |
| R1 | 5K1 | 1 | I²C devices |
| R4 | 5K1 | 1 | I²C devices |
| R107 | 1K0 | 1 | Supporting circuitry and interconnect |
| R103 | 1K0 | 1 | Supporting circuitry and interconnect |
| C102 | 18n | 1 | Supporting circuitry and interconnect |
| C101 | 18n | 1 | Supporting circuitry and interconnect |
| R121 | 1K0 | 1 | Supporting circuitry and interconnect |
| R119 | 1K0 | 1 | Supporting circuitry and interconnect |
| C112 | 18n | 1 | Supporting circuitry and interconnect |
| C107 | 18n | 1 | Supporting circuitry and interconnect |
| R133 | 1K0 | 1 | Supporting circuitry and interconnect |
| R129 | 1K0 | 1 | Supporting circuitry and interconnect |
| C118 | 18n | 1 | Supporting circuitry and interconnect |
| C117 | 18n | 1 | Supporting circuitry and interconnect |
| R139 | 1K0 | 1 | Supporting circuitry and interconnect |
| R138 | 1K0 | 1 | Supporting circuitry and interconnect |
| C126 | 18n | 1 | Supporting circuitry and interconnect |
| C125 | 18n | 1 | Supporting circuitry and interconnect |
| C15 | 100n 100V | 1 | Supporting circuitry and interconnect |
| SW9 | DIP04 | 1 | Supporting circuitry and interconnect |
| SW1 | DIP04 | 1 | Supporting circuitry and interconnect |
| SW4 | DIP04 | 1 | Supporting circuitry and interconnect |
| SW7 | DIP04 | 1 | Supporting circuitry and interconnect |
| F1 | 500mA/1A | 1 | Supporting circuitry and interconnect |
| +5V | TP | 1 | Supporting circuitry and interconnect |
| +3V3 | TP | 1 | Supporting circuitry and interconnect |
| +VBUS | TP | 1 | Supporting circuitry and interconnect |
| R17 | 5K1 | 1 | I²C devices |
| SJ103 | PAD-SJ1W | 1 | I²C devices |
| SJ101 | PAD-SJ1W | 1 | I²C devices |
| R130 | 5K1 | 1 | I²C devices |
| R132 | 5K1 | 1 | I²C devices |
| C2 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| R16 | 5K1 | 1 | I²C devices |
| R104 | 5K1 | 1 | I²C devices |
| SW10 | DIP06 | 1 | SPI, radio, and storage |
| U100 | DS3231SN | 1 | I²C devices |
| R100 | 5K1 | 1 | I²C devices |
| C100 | 100n 100V | 1 | Supporting circuitry and interconnect |
| J1 | Batt | 1 | I²C devices |
| R23 | 5K1 | 1 | I²C devices |
| RTC_!RST | TP | 1 | I²C devices |
| C18 | 100n 100V | 1 | I²C devices |
| PWM | TP | 1 | GPIO, analogue, and local control |
| Q2 | BSS138 | 1 | GPIO, analogue, and local control |
| Q3 | BSS138 | 1 | GPIO, analogue, and local control |
| JP8 | 2P | 1 | Supporting circuitry and interconnect |
| JP9 | 2P | 1 | Supporting circuitry and interconnect |

</details>

## IPEM PiHat Lite — 1.2503.103

<a href="https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM PiHat Lite — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2.png" alt="IPEM PiHat Lite board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- External Pi-compatible host; no fitted ESP32.
- Reduced assembly: no ADC, RTC, DAC, or relays.
- Host / external supply → NCP167 → 3.3 V.

Schematic source: **IPEM Raspberry Pi PiHat Lite ATM90E36 1.2503.103.sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 158 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| JP6 | DNP | 1 | I²C devices |
| C17 | 100n 100V | 1 | Supporting circuitry and interconnect |
| S1 | TS36CA | 1 | I²C devices |
| R123 | 100K | 1 | SPI, radio, and storage |
| R122 | 1K0 | 1 | SPI, radio, and storage |
| CF1 | TP | 1 | SPI, radio, and storage |
| CF2 | TP | 1 | SPI, radio, and storage |
| ZX3 | TP | 1 | SPI, radio, and storage |
| WO | TP | 1 | SPI, radio, and storage |
| J101 | PAD-SJ2W-CLOSED | 1 | Supporting circuitry and interconnect |
| J100 | PAD-SJ2W-CLOSED | 1 | Supporting circuitry and interconnect |
| I1N | TP | 1 | SPI, radio, and storage |
| I1P | TP | 1 | SPI, radio, and storage |
| CT1(A) | PJ321 | 1 | Supporting circuitry and interconnect |
| R102 | 2R4 | 1 | Supporting circuitry and interconnect |
| R101 | 2R4 | 1 | Supporting circuitry and interconnect |
| C103 | 18n | 1 | SPI, radio, and storage |
| C104 | 18n | 1 | SPI, radio, and storage |
| R108 | 1K0 | 1 | SPI, radio, and storage |
| R109 | 1K0 | 1 | SPI, radio, and storage |
| CT2(B) | PJ321 | 1 | Supporting circuitry and interconnect |
| R114 | 2R4 | 1 | Supporting circuitry and interconnect |
| R110 | 2R4 | 1 | Supporting circuitry and interconnect |
| C110 | 18n | 1 | SPI, radio, and storage |
| C111 | 18n | 1 | SPI, radio, and storage |
| R118 | 1K0 | 1 | SPI, radio, and storage |
| R120 | 1K0 | 1 | SPI, radio, and storage |
| CT3(C) | PJ321 | 1 | Supporting circuitry and interconnect |
| R128 | 2R4 | 1 | Supporting circuitry and interconnect |
| R126 | 2R4 | 1 | Supporting circuitry and interconnect |
| C115 | 18n | 1 | SPI, radio, and storage |
| C116 | 18n | 1 | SPI, radio, and storage |
| R125 | 1K0 | 1 | SPI, radio, and storage |
| R127 | 1K0 | 1 | SPI, radio, and storage |
| CT4(N) | PJ321 | 1 | Supporting circuitry and interconnect |
| R137 | 2R4 | 1 | Supporting circuitry and interconnect |
| R135 | 2R4 | 1 | Supporting circuitry and interconnect |
| C119 | 18n | 1 | SPI, radio, and storage |
| C120 | 18n | 1 | SPI, radio, and storage |
| R131 | 1K0 | 1 | SPI, radio, and storage |
| R134 | 1K0 | 1 | SPI, radio, and storage |
| C10 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C9 | 100n 100V | 1 | Supporting circuitry and interconnect |
| U2 | ATM90E36A-AU | 1 | SPI, radio, and storage |
| X1 | 16.384MHz | 1 | SPI, radio, and storage |
| C6 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C7 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C5 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C8 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C4 | 100n 100V | 1 | SPI, radio, and storage |
| JP3 | DNP | 1 | Supporting circuitry and interconnect |
| JP4 | DNP | 1 | Supporting circuitry and interconnect |
| JP5 | DNP | 1 | Supporting circuitry and interconnect |
| JP7 | DNP | 1 | Supporting circuitry and interconnect |
| I2N | TP | 1 | SPI, radio, and storage |
| I2P | TP | 1 | SPI, radio, and storage |
| I3N | TP | 1 | SPI, radio, and storage |
| I3P | TP | 1 | SPI, radio, and storage |
| I4N | TP | 1 | SPI, radio, and storage |
| I4P | TP | 1 | SPI, radio, and storage |
| R111 | 1K0 | 1 | SPI, radio, and storage |
| R115 | 1K0 | 1 | SPI, radio, and storage |
| R116 | 100K | 1 | SPI, radio, and storage |
| R112 | 100K | 1 | SPI, radio, and storage |
| C106 | 18n | 1 | SPI, radio, and storage |
| C105 | 18n | 1 | SPI, radio, and storage |
| C109 | 18n | 1 | SPI, radio, and storage |
| C108 | 18n | 1 | SPI, radio, and storage |
| C114 | 18n | 1 | SPI, radio, and storage |
| C113 | 18n | 1 | SPI, radio, and storage |
| R14 | DNP | 1 | Supporting circuitry and interconnect |
| D5 | Red | 1 | Supporting circuitry and interconnect |
| D6 | Green | 1 | Supporting circuitry and interconnect |
| D7 | Blue | 1 | Supporting circuitry and interconnect |
| D8 | Yellow | 1 | Supporting circuitry and interconnect |
| CF3 | TP | 1 | SPI, radio, and storage |
| CF4 | TP | 1 | SPI, radio, and storage |
| ZX2 | TP | 1 | SPI, radio, and storage |
| ZX1 | TP | 1 | SPI, radio, and storage |
| IRQ2 | TP | 1 | SPI, radio, and storage |
| IRQ1 | TP | 1 | SPI, radio, and storage |
| VP3 | TP | 1 | SPI, radio, and storage |
| VP2 | TP | 1 | SPI, radio, and storage |
| VP1 | TP | 1 | SPI, radio, and storage |
| RST | TP | 1 | SPI, radio, and storage |
| SJ100 | PAD-SJ2W | 1 | Supporting circuitry and interconnect |
| PCB1 | DNP | 1 | SPI, radio, and storage |
| R113 | 1K0 | 1 | SPI, radio, and storage |
| R117 | 1K0 | 1 | SPI, radio, and storage |
| R124 | 1K0 | 1 | SPI, radio, and storage |
| C1 | 100n 100V | 1 | I²C devices |
| R13 | 5K1 | 1 | SPI, radio, and storage |
| R9 | 5K1 | 1 | I²C devices |
| R18 | 5K1 | 1 | I²C devices |
| R19 | 5K1 | 1 | I²C devices |
| R12 | 5K1 | 1 | SPI, radio, and storage |
| R22 | 5K1 | 1 | SPI, radio, and storage |
| R20 | 5K1 | 1 | SPI, radio, and storage |
| R21 | 5K1 | 1 | SPI, radio, and storage |
| TB1 | DNP | 1 | Supporting circuitry and interconnect |
| R5 | 5K1 | 1 | SPI, radio, and storage |
| R6 | 5K1 | 1 | SPI, radio, and storage |
| R7 | 5K1 | 1 | SPI, radio, and storage |
| R8 | 5K1 | 1 | SPI, radio, and storage |
| D1 | Red | 1 | Supporting circuitry and interconnect |
| R2 | 5K1 | 1 | Supporting circuitry and interconnect |
| U4 | PCA9671 | 1 | I²C devices |
| SW8 | DIP04 | 1 | I²C devices |
| SW5 | DIP04 | 1 | I²C devices |
| SW2 | DIP04 | 1 | I²C devices |
| SW6 | DIP06 | 1 | SPI, radio, and storage |
| SW3 | DIP04 | 1 | SPI, radio, and storage |
| R11 | 5K1 | 1 | Supporting circuitry and interconnect |
| R10 | 5K1 | 1 | Supporting circuitry and interconnect |
| U101 | NCP167BMX330 | 1 | Supply and power distribution |
| C122 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C123 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| C124 | 10u 6V3 | 1 | Supporting circuitry and interconnect |
| D2 | Blue | 1 | Supporting circuitry and interconnect |
| D4 | Red | 1 | Supporting circuitry and interconnect |
| D3 | Green | 1 | Supporting circuitry and interconnect |
| R3 | 5K1 | 1 | I²C devices |
| R1 | 5K1 | 1 | I²C devices |
| R4 | 5K1 | 1 | I²C devices |
| R107 | 1K0 | 1 | Supporting circuitry and interconnect |
| R103 | 1K0 | 1 | Supporting circuitry and interconnect |
| C102 | 18n | 1 | Supporting circuitry and interconnect |
| C101 | 18n | 1 | Supporting circuitry and interconnect |
| R121 | 1K0 | 1 | Supporting circuitry and interconnect |
| R119 | 1K0 | 1 | Supporting circuitry and interconnect |
| C112 | 18n | 1 | Supporting circuitry and interconnect |
| C107 | 18n | 1 | Supporting circuitry and interconnect |
| R133 | 1K0 | 1 | Supporting circuitry and interconnect |
| R129 | 1K0 | 1 | Supporting circuitry and interconnect |
| C118 | 18n | 1 | Supporting circuitry and interconnect |
| C117 | 18n | 1 | Supporting circuitry and interconnect |
| R139 | 1K0 | 1 | Supporting circuitry and interconnect |
| R138 | 1K0 | 1 | Supporting circuitry and interconnect |
| C126 | 18n | 1 | Supporting circuitry and interconnect |
| C125 | 18n | 1 | Supporting circuitry and interconnect |
| C15 | 100n 100V | 1 | Supporting circuitry and interconnect |
| SW9 | DIP04 | 1 | Supporting circuitry and interconnect |
| SW1 | DIP04 | 1 | Supporting circuitry and interconnect |
| SW4 | DIP04 | 1 | Supporting circuitry and interconnect |
| SW7 | DIP04 | 1 | Supporting circuitry and interconnect |
| +5V | TP | 1 | Supporting circuitry and interconnect |
| +3V3 | TP | 1 | Supporting circuitry and interconnect |
| +VBUS | TP | 1 | Supporting circuitry and interconnect |
| R17 | 5K1 | 1 | I²C devices |
| SJ103 | PAD-SJ1W | 1 | I²C devices |
| SJ101 | PAD-SJ1W | 1 | I²C devices |
| R130 | 5K1 | 1 | I²C devices |
| R132 | 5K1 | 1 | I²C devices |
| SW10 | DIP06 | 1 | SPI, radio, and storage |
| J1 | TYPE C 6P | 1 | Supporting circuitry and interconnect |
| R15 | 5K1 | 1 | Supporting circuitry and interconnect |
| R16 | 5K1 | 1 | Supporting circuitry and interconnect |
| F2 | 500mA/1A | 1 | Supporting circuitry and interconnect |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/IPEM-Pi-PiHat-1.2503.103-Schematic)
