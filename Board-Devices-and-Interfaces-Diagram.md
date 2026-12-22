# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Schematic-Diagrams) provide the component-level wiring.

## IPEM PiHat — full — 1.2604.104

<a href="https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2.pdf?v=258a07bf06eb9091" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM PiHat — full — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2.svg?v=d96045ece948b1ee" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2.png?v=4bf2377a24766e25" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-pihat-Board-Devices-and-Interfaces-1.2604.104-r2.png?v=4bf2377a24766e25" alt="IPEM PiHat — full board devices and interfaces diagram" /></a>

**Open the image in a new tab, then click it to zoom to 100%.** The browser initially fits the image to the window. The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- External Pi-compatible host; no fitted ESP32.
- PCA9671 also controls meter, relays, and LEDs.
- Host / external supply → NCP167 → 3.3 V.


## IPEM PiHat Lite — 1.2503.103

<a href="https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2.pdf?v=7d6ea3a9dac33ab7" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM PiHat Lite — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2.svg?v=4cfb48770f44e8dd" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2.png?v=27d5c2e1de3e5239" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/pihat-lite-Board-Devices-and-Interfaces-1.2503.103-r2.png?v=27d5c2e1de3e5239" alt="IPEM PiHat Lite board devices and interfaces diagram" /></a>

**Open the image in a new tab, then click it to zoom to 100%.** The browser initially fits the image to the window. The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- External Pi-compatible host; no fitted ESP32.
- Reduced assembly: no ADC, RTC, DAC, or relays.
- Host / external supply → NCP167 → 3.3 V.


## Related references

- [Board devices and functions](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Schematic-Diagrams)
