IPEM PiHat is available in two variants:

* IPEM PiHat
* IPEM PiHat Lite

A comparison table is available [Comparison Table](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/Comparison-Table)

-   **Compact**  and  **Flexible Design**  SDK Board
    -   All connections are  **low voltage**, for  **safe operation**
    -   **Easy to interface**
    -   Designed to fit on a Raspberry Pi
    -   Designed to easily Interface other MCUs
-    **ATM90E36**  Energy Monitor
        - Measures Currents
            -   Single phase
            -   Two phase
            -   Dual phase
            -   Split phase
            -   Three-phase four-wire (3P4W, Y0)
            -   Three-phase three-wire (3P3W, Y or Δ), systems.
        - 3 x Phases Line CT Clamp Input
            -   Example YHDC SCT013000
        - 1 x Phase Neutral CT Clamp
            -   Example YHDC SCT013000
            -   Only Required for Three-phase four-wire (3P4W)
        - 3 x Voltage Inputs (AC RMS)
            - Single Phases use same AC Input on all three
            - Three Phase use separate AC Input on each
        - DMA Mode (Logging via SPI)
            - Power Modes Settings
            - Auto DMA selection option via GPIO
            - SPI Interface
-   **PCA9671**  GPIO Expander
    -   I2C GPIO Expander
    -   Up to 64 Addresses
    -   Allows Stacking of IPEM PiHat Lite
    -   Controls the ATM90E36 /CS and GPIO
    -   I2C Interface
-   **DS3231**  RTC
    -   Accurate Real Time Clock
    -   Battery Back Up Option
    -   I2C Interface
-   **24C64**  EEPROM
    -   Parameter Settings
    -   Logging
    -   I2C Interface
 - **MCP4728** DAC
	 - 12bit I2C DAC
	 - Four Independent Buffered Output Channels
	 - Configured for Default DAC Out, or Modulated (Example MPPT)
		 - Configurable Solder Pads
	 - On-Board DAC EEPROM (For DAC Codes and Addressing)
	 - Can be configured to drive DAC based on CT Clamp Current / Power
    -   I2C Interface
 - **ADS1115** ADC
	 - 16bit I2C DAC 
	 - Independent Analogue Inputs
		 - 4 x Single Ended
		 - 2 x Differential Pairs
    -   I2C Interface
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
    -   I2C Interface
-   **Isolated Outputs**
    -   Two Relays for Isolated NC or NO outputs
    -   Max 2A 30V DC
    -   Interfaces to GPIO Expander
-   **Programmable Button** User  
    -   User General Use
    -   Interfaces to GPIO Expander
-   **Solder Pads** User  
    -   User Configuration General Use
    -   2 x Solder Pads
    -   Interfaces to GPIO Expander
-   **RGB Status LED** User  
    -   User Configurable
    -   Interfaces to GPIO Expander
-   **Power LED**
    -   On 3V3
-   **ATM CT LEDs**
    -   CF1 - Active
    -   CF2 - ReActive
    -   CF3 - Fundamental
    -   CF4 - Harmonic
-   **IPEM PiHat Power**
    -   Designed to take 5V power from Raspberry Pi Header
    -   Internal 5V to 3V3 LDO Power Supply
-   **IPEM PiHat Lite Power**
    -   Designed to take 5V power from Raspberry Pi Header
    -   Internal 5V to 3V3 LDO Power Supply
    -   Can be powered via Type C UCB
	    - This also feeds 5V to Pi Header (Raspberry Pi), and other stacked PiHat boards.
-   **PCB** designed the same size as a Raspberry Pi.
    -   Also allows for the optional OLED display to be included, or not.
    -   Size**  85 mm x 55 mm
------------

**In The Box**

Details and photos to follow.

You will need to provide a CT Current Clamp. Ideally a YHDC SCT-013-000.  A Rogowski Current Transformer may be used for very high currents or specialist measurements.

All test code is OPEN SOURCE and although is is not intended for real world use, it may be freely used, or modified as needed. It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.