The IPEM PiHat has two independent isolated relay outputs 

They provide a safe method for switching external devices and circuits.

### Relay Specification

The relays specifications are:

* Part Number: G6K-2F-Y-5V 
* Contacts: DPDT (Double Pole Double Throw) 
* Contact rating 1A at 30V DC
* Contact plating: Silver and Gold

### Relay Output Specification

The two PCB connections are paralleling the two contacts in each relay, so doubling the available contact current to 2A @ 30V DC maximum.

### Relay Driver

The relays are driven from two PCA9671 GPIO via a transistor to 5V.

The transistor are driven from two GPIOs on the PCA9671

Each relay has a LED to indicate activity.

* RELAY 1 to PCA9671 P16
* RELAY 2 to PCA9671 P17

### PCB Relay

The below image shows the two relays, output connections and representative relay contact topology.

![IPEM PiHat Isolated Relay Outputs](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20PiHat%20Isolated%20Relays.jpg)

