# F28379D Motor Driver & Signal Conditioning Board

[![KiCad CI (KiBot)](https://github.com/suvamseth/F28379d_Motor_Driver/actions/workflows/kibot.yml/badge.svg)](https://github.com/suvamseth/F28379d_Motor_Driver/actions/workflows/kibot.yml)
[![KiCad 9](https://img.shields.io/badge/KiCad-9.0-314CB0?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![Interactive Schematic & PCB](https://img.shields.io/badge/Inspect_in-KiCanvas-2EA44F?logo=github)](https://kicanvas.org/?github=https://github.com/suvamseth/F28379d_Motor_Driver)
[![Interactive 3D Viewer](https://img.shields.io/badge/View_in-3D_Interactive-FF6F00?logo=webgl)](https://suvamseth.github.io/F28379d_Motor_Driver/)

A custom 4-layer motor driver interface and signal conditioning daughterboard designed for the **Texas Instruments LAUNCHXL-F28379D** (TMS320F28379D C2000 DSP). Built for inverter control (Motor Driver Uses), isolated voltage/current sensing, and differential encoder/communication interfacing.

---

## Board Previews

| Top View | Bottom View |
| :---: | :---: |
| ![Top 3D Render](docs/images/top.png) | ![Bottom 3D Render](docs/images/bottom.png) |

> **Tip:** Click **[View in 3D Interactive](https://suvamseth.github.io/F28379d_Motor_Driver/)** to rotate and zoom the full-color 3D PCB in your browser, or **[Inspect in KiCanvas](https://kicanvas.org/?github=https://github.com/suvamseth/F28379d_Motor_Driver)** to browse the schematics and copper layers live.

---

## Key Specifications

| Parameter | Specification |
| :--- | :--- |
| **Target Controller** | TI `LAUNCHXL-F28379D` (TMS320F28379D Dual-Core DSP) |
| **PCB Stackup** | 4-Layer FR-4 |
| **Current Sensing** | `LEM LA 55-P` Hall-Effect Current Transducers |
| **Voltage Sensing** | 3-Phase Isolated Sensing (`R_in`, `Y_in`, `B_in`) with `AMC1304M25DW` |
| **Signal Conditioning** | `ADA4522-2` Precision Zero-Drift Op-Amps |
| **Differential Interface** | `MAX3096` RS-422 / RS-485 Receiver with Logic Level Shifting |
| **Power Architecture** | Isolated DC-DC (`HI-LINK VRB1205LD-10WR3`) + Regulated Logic Rails |

---

## Repository Structure

```text
F28379d_Motor_Driver/
├── .github/workflows/kibot.yml   # Automated ERC, DRC, and fabrication build pipeline
├── config.kibot.yaml             # KiBot recipe for Gerbers, BOM, iBOM, and PDFs
├── docs/                         # Interactive 3D viewer, renders, and datasheets
├── F28379d_Motor_Driver.kicad_*  # Core KiCad 9 schematic, PCB, and project files
├── Power_supply_unit.kicad_sch   # Isolated power supply sub-sheet
└── LEM_LA_55P_Current_Sensing.kicad_sch  # Current sensing sub-sheet