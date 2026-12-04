As an alternative to the Raspberry Pi, another option of using an ESP based board may be used.

## Board Options

In testing, the **IPEM PiHat** and **IPEM PiHat Lite** are connected to both a Raspberry Pi and also an [ESPUno Pi Zero](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V) board.

The initial reason for this was that the FLIX firmware was already used for the IPEM boards, and FLEX for EPEM.  So, it seemed a good idea to also test the PiHat version of the boards, using an ESP based board.

## Test Jig Using ESPuno Pi Zero
![IPEM PiHat - Test Jig using Espuno Pi Zero.](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Test%20Jig%20using%20Espuno%20Pi%20Zero..jpg)

![IPEM PiHat with ESPUno Pi Zero - Being Tested](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20with%20ESPUno%20Pi%20Zero%20-%20Being%20Tested.jpg)

## Remember to Solder the Pi Header!
![IPEM PiHat - Remember to SOLDER the Pi Header!](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20-%20Remember%20to%20SOLDER%20the%20Pi%20Header!.png)

#### IPEM PiHat with Display

![IPEM PiHat with ESPUno Pi Zero - Being Tested](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20with%20Display.jpg)

#### IPEM PiHat with ESPUno Pi Zero - Being Tested

![alt](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20with%20ESPUno%20Pi%20Zero%20-%20Being%20Tested.jpg)

### Direct GPIO

The FLEX firmware drives the IPEM PiHat's directly, so the GPIO Expander is not used.  You can do the same with the Pi.  The expander really only used when adding extra boards, or wanting GPIO flexibility.

The photo also shows the [PEPS](https://github.com/DitroniX/PEPS-Raspberry-Pi-Expansion-Port-Status) board on the top, which is great when diagnosing any GPIO settings, by visually seeing the state of every GPIO.

### GPIO Expander Address

It is important to set the PIO Expander address to something other than 0x20, or it will conflict with the GPIO Expander on the ESPUno Pi Zero.

You can see the GPIO settings in the Config.h file.  Snippet below.

    // ################################ PCA9671 GPIO Expander Configuration ################################
    
    // Define I2C (Addresses)
    
    #define I2C_Address_EPZ 0x20 // ESPuno Pi Zero PCA9671 (0x20 Default - Avoid Conflicts)
    
    #define I2C_Address_IPH 0x10 // IPEM PiHat PCA9671 (0x10 Default - Set Switch - Avoid Conflicts)

### Firmware

The firmware which is used on the ESPuno Pi Zero, is a tweaked version of FLIX.  Code changes relate to GPIO matrix differences, other than that, it is the same code.

Code can be found [here](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware/tree/main/Code)

[FliX Development Code - IPEM PiHat - ESPuno Pi Zero](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware/tree/main/Code/FliX%20Development%20Code%20-%20IPEM%20PiHat%20-%20ESPuno%20Pi%20Zero)