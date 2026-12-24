# RP2040 Pressure Transducer PCB

## Project Overview

This project contains the KiCad design files for an RP2040-based pressure measurement board developed for the UNL Rocket Propulsion Group (RPG).

The board is designed to interface with an Ashcroft E2G pressure transducer (0–1000 psig) using a 4–20 mA current-loop signal.

## Hardware Design

The PCB incorporates:

- **RP2040:** Microcontroller responsible for acquiring pressure measurements.
- **MIC2288:** DC-DC boost converter designed to generate approximately 24 V from a 5 V supply.
- **MAX14626:** Current limiter for the sensor interface.
- **100 Ω sensing resistor:** Converts the 4–20 mA signal into a 0.4–2.0 V measurement for the RP2040 ADC.
- **USB-C:** Power and programming interface.

## Project Status

The schematic and PCB layout have been completed in KiCad. The design is awaiting physical fabrication and hardware validation.

## Design Files

This folder is intended to contain the KiCad project, schematic, PCB layout, and associated custom component libraries.
