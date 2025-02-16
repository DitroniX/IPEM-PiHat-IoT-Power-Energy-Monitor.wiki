# IPEM PiHat is available in two variants:
* IPEM PiHat
* IPEM PiHat Lite

A comparison table is available [Comparison Table](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Comparison-Table)

# The IPEM PiHat top-level features include:

  **Compact**  and  **Flexible Design**  SDK Board
    -   All connections are  **low voltage**, for  **safe operation**
    -   **Easy to interface**
-   _Designed to fit on a Raspberry Pi
    -   **ATM90E36**  Energy Monitor
        -   3 x Phases Line CT Clamp Input
            -   Example YHDC SCT013000
        -   3 x Voltage Inputs (AC RMS)
        -   1 x Phase Neutral CT Clamp
        -   DMA Mode (Logging via SPI)
        -   Power Modes Settings
        -   Auto DMA selection option via GPIO
-   **DS3231**  RTC
    -   Accurate Real Time Clock
    -   Battery Back Up
-   **24C64**  EEPROM
    -   Parameter Settings
    -   Logging
 - **MCP4728** DAC
	 - 12bit I2C DAC
	 - Four Independent Buffered Output Channels
	 - Configured for Default DAC Out, or Modulated (Example MPPT)
		 - Configurable Solder Pads
	 - On-Board DAC EEPROM (For DAC Codes and Addressing)
	 - Can be configured to drive DAC based on CT Clamp Current / Power
 - **ADS1115** ADC
	 - 16bit I2C DAC 
-   **OLED I2C**
    -   I2C Interface
    -   OLED I2C Connector
        -   Configurable Power Pins
-   **AC Low Voltage**  Input (for Safety)
    -   Power safely derived from a SELV / Wall AC/AC Power Supply
        -   8 to 12V AC RMS
        -   Examples GreenBrook DAT01A or TLC TC TR7
-   **TMP102** Temperature 
    -   Digital Ambient Temperature Monitor
    -   I2C Controlled
-   **Isolated Outputs**
    -   Two Relays for Isolated NC or NO outputs
    -   Max 2A 30V DC
-   User  **Programmable Button**
-   **RGB Status LED**
    -   User Configurable
-   **Power LED**
    -   On 3V3
-   **ATM CT LEDs**
    -   CF1 - Active
    -   CF2 - ReActive
    -   CF3 - Fundamental
    -   CF4 - Harmonic
-   **PCB** designed the same size as a Raspberry Pi.
    -   Also allows for the optional OLED display to be included, or not.
    -   Size**  85 mm x 55 mm