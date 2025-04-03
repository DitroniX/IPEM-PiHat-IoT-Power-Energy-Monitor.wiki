The **IPEM PiHat** and **IPEM PiHat Lite**, IoT Power Energy Monitor boards, have been designed to be flexible and whilst providing Energy Monitoring functionality, it also has other options for experimenting.

The boards have a four input terminal block, which allows you to provide a _low voltage_ AC 'signal' which is used by the ATM90E36 to synchronise the mains electricity sinewave and determine the flow of energy, i.e. import and export.

A low voltage AC signal (8 to 12V AC RMS), is typically provided, for safety reasons, via SELV mains transformer.  

Most users use a Bell Transformer, such as a GreenBrook DAT01A. or TLC TC TR7.   You could use a 'wall wart' type power supply but this MUST be an AC _transformer _type and NOT a switched mode.

## Connections

These low voltage AC signal connections go to the ATM90E36 ATM_V1P, ATM_V2P and ATM_V3P inputs.

Connections are:

* 1 - Phase 1
* 2 - Phase 2
* 3 - Phase 3
* COM - Common

##  Single Phase

This is the typical house or office, where you have a single phase supply.

In this 'mode' the board is able to monitor three separate circuits, all on the same phase.  An example is the house, inverter and garage.

When using single phase mode, you will need to connect/ short, inputs 1, 2, and 3 together.  A solder pad is provided on the bottom of the board which does the same thing.  Simply solder 123 together and use any AC input.

The other side of the low voltage transformer will go to the COM (common), connection.

## Split (or Dual) Phase

This is a typical house or office in the USA, where two 110-115V AC supplies are brought into the premises.

In this instance, ONLY inputs 1 and 3 are used.  This applies to both low voltage AC signal connections and current transformer inputs.

For split phase to be correctly measured, you will need to use the [DIP Switches](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/DIP-Switch-Configuration) to configure to SPLIT PHASE.  

Two, low voltage transformers will be required for split phase.

## Three Phase

This is typically for commercial or industrial use, where a full three phase supply is used.

Three phase can be:

* Three-phase three-wire (3P3W, Y or Δ)
* Three-phase four-wire (3P4W, Y0)

In this instance, three low voltage transformers will be required, once for each phase.

When measuring three-phase four-wire (3P4W, Y0) circuits, you will need to use four CT Clamps.  One on each phase and one on neutral.








