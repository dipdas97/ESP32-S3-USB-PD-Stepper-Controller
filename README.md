# ESP32-S3 TMC2209 USB-PD Stepper Controller

A 4-layer stepper motor controller PCB designed in KiCad integrating an **ESP32-S3** module (`U1`), **TMC2209** stepper driver (`U3`), and USB-PD / power regulation stages.

## Board & Circuit Overview
- **Main Controller:** **ESP32-S3** (`U1`) with antenna region, control buttons (`SW1`, `SW2`), and debug/programming headers (`J4`, `J5`)
- **Stepper Driver & Motor Stage:** **TMC2209** (`U3`) with motor/power connectors (`J2`, `J3`) and current/filtering passives
- **Power & USB-PD Stage:** USB/power interface (`J1`), regulator/power ICs (`U2`, `U4`, `U5`), inductors (`L1`, `L2`), diodes (`D1`–`D8`), capacitors, and resistors across a 4-layer stackup (`F_Cu`, `In1_Cu`, `In2_Cu`, `B_Cu`)

## Repository Files
- `Step2B_2.kicad_pro`, `Step2B_2.kicad_sch`, `Step2B_2.kicad_pcb` — KiCad project, schematic, and 4-layer PCB layout files
- `Step2B_2-*.gbr` — 4-layer Gerber fabrication files (`F_Cu`, `In1_Cu`, `In2_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `Step2B_2-*.drl` & `Step2B_2-job.gbrjob` — Through-hole, blind/buried drill, and Gerber job files
- `ESP32-S3 TMC2209 USB-PD Stepper Controller.jpg` — 3D PCB preview image

## Status
- 4-layer PCB layout, 3D preview, and Gerber/drill outputs prepared in KiCad (excluding `*.lck`, `*.kicad_prl`, and `*_Paste.gbr`).
```[cite: 15, 16]
