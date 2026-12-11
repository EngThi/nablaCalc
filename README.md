# ∇Calc

A handheld scientific calculator design based on the ESP32-S3, with a 2.2-inch SPI display, an OV5640 camera, and a custom 4-layer PCB in a modular 3D-printed enclosure.

![NablaCalc 3D Assembly Render](hardware/assets/nabla_assembly_render.png)

## Project status

The hardware design is ready for prototype fabrication:

- **PCB:** Custom 4-layer board (84 × 85 mm), designed in EasyEDA Pro and DRC-checked.
- **Enclosure:** Modular multi-part 3D model with a sliding camera shutter.
- **Keyboard:** 7×7 matrix with an MCP23017 I/O expander; the switch layout is on a separate PCB.
- **Firmware:** ESP-IDF project with initial I2C and SPI peripheral setup.

## Hardware

- **MCU:** ESP32-S3-WROOM-1-N16R8 (16 MB Flash, 8 MB PSRAM)
- **Display:** 2.2-inch 320×240 TFT LCD (ILI9341 via SPI)
- **Camera:** 5 MP OV5640 autofocus module (DVP) with a mechanical cover
- **Power:** USB-C charging with TP4056 and TPS63001 buck-boost (3.3 V rail)
- **Storage:** MicroSD slot (SPI)
- **Keypad:** 7×7 matrix via MCP23017 I2C expander

## Design files

- [Mainboard PCB source](hardware/pcb/source/NablaCalc_PCB.epro2) and [schematic](hardware/pcb/source/NablaCalc_Schematic.epro2)
- [Fabrication outputs and BOM](hardware/pcb/)
- [Mainboard component BOM](hardware/bom/NablaCalc_Mainboard_BOM.csv)
- [External components and interface requirements](hardware/bom/NablaCalc_External_Parts.csv)
- [Manual-assembly component list](hardware/bom/NablaCalc_Manual_Assembly_BOM.csv)
- [Keyboard sub-PCB](hardware/segunda_pcb/)
- [Modular 14 mm enclosure](mechanical/modular_14mm/)
- Onshape 3D assembly (see exported models in [mechanical/onshape_exports](mechanical/onshape_exports/))
- [Firmware source](firmware/nabla_firmware/)

See [LICENSE](LICENSE) for license terms.
