# Electronics Folder — SleepyLoRa Project

This folder contains all the electronics design files, schematics, PCB layouts, and bills of materials (BOM) for the SleepyLoRa Blinds System. The electronics are designed to be easy to assemble, cost-effective, and reliable for DIY smart blinds control.

## Structure
- **bom.csv** — Common components and extras used across all devices (master, slave, gateway, etc.).
- **Master/** — Schematics, PCB layout, and device-specific BOM for the SleepyLoRaMaster (blind actuator/master controller).
- **Slave/** — Schematics, PCB layout, and device-specific BOM for the SleepyLoRaSlave (slave blind actuator).


Each device folder contains:
- KiCad project files (`.pro`, `.sch`, `.kicad_pcb`, etc.)
- Gerber files for PCB manufacturing
- Device-specific BOM (bill of materials)

## How to Use
1. Review `bom.csv` for the list of common components and extras needed for all devices.
2. For each actuator (Master, Slave):
   - Open the corresponding folder for full schematics, PCB layout, and device-specific BOM.
   - Use the KiCad files to view or modify the design.
   - Use the Gerber files to order PCBs from your preferred manufacturer.
   - Use the device-specific BOM to order parts for that device.
   - For the Master, order `Blind_SleepyLoRa-V2_2.zip`. It uses a smaller 6 x 3.5 mm button (APEM MJTP1250) that clears the Heltec board. The older `Blind_SleepyLoRa-V2_1.zip` has holes for a 2-pin 6 x 6 mm button, which overlaps the Heltec slightly.
   - For the Slave, order `Blind_SleepyLoRa_Slave-V2_1.zip`. The older `Blind_SleepyLoRa_Slave-V2.zip` needs a wire from GPIO3 to the R1 pad marked `/p1` in KiCad, because the firmware reads the potentiometer reference voltage on GPIO3.
3. The gateway needs no PCB. It is a bare Heltec Wireless Stick Lite V3 and a LoRa antenna, powered by USB-C. See [the gateway case](../3d_prints/Gateway/README.md) for its parts, printing and assembly.
4. Assemble the PCBs according to the schematics and BOMs.

## Notes
- All designs are open-source and provided as-is for DIY use.
- If you make improvements or modifications, please consider contributing back to the project!

## License
SPDX-License-Identifier: MIT

---
For questions or support, open an issue on the main [SleepyLoRa GitHub repository](https://github.com/Hootie81/SleepyLoRa).
