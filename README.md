<p align="center">
  <img src="docs/images/banner.png" alt="F28379D Motor Driver & Signal Conditioning Board" width="100%">
</p>

<h1 align="center">F28379D Based Inverter Control & Signal Conditioning Board</h1>

<p align="center">
  A 4-layer motor-driver interface and signal-conditioning daughterboard for the<br>
  <b>TI LAUNCHXL-F28379D</b> (TMS320F28379D C2000 dual-core DSP).
</p>

<p align="center">
  <a href="https://github.com/suvamseth/F28379d_Inverter_Controller/actions/workflows/kibot.yml"><img src="https://github.com/suvamseth/F28379d_Inverter_Controller/actions/workflows/kibot.yml/badge.svg" alt="KiCad CI (KiBot)"></a>
  <a href="https://www.kicad.org/"><img src="https://img.shields.io/badge/KiCad-9.0-314CB0?logo=kicad&logoColor=white" alt="KiCad 9"></a>
  <a href="https://kicanvas.org/?github=https://github.com/suvamseth/F28379d_Inverter_Controller"><img src="https://img.shields.io/badge/Inspect_in-KiCanvas-2EA44F?logo=github" alt="Interactive Schematic & PCB"></a>
  <a href="https://suvamseth.github.io/F28379d_Inverter_Controller/"><img src="https://img.shields.io/badge/View_in-3D_Interactive-FF6F00?logo=webgl" alt="Interactive 3D Viewer"></a>
</p>


<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-board-previews">Previews</a> •
  <a href="#-key-specifications">Specs</a> •
  <a href="#-repository-structure">Structure</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

---

## Overview

This board sits on top of the LAUNCHXL-F28379D and handles the analog and interface work needed for **inverter based motor control**:

-  **Isolated voltage sensing** on three phases (`R_in`, `Y_in`, `B_in`)
-  **Hall-effect current sensing** with precision op-amp conditioning
-  **Differential encoder / communication interfacing** with logic-level shifting
-  **Isolated power supply** with regulated logic rails

---

## Board Previews

<p align="center">
  <img src="docs/images/real.jpeg" width="65%" alt="Assembled F28379D Motor Driver board">
  <br>
  <sub>Assembled board</sub>
</p>

<p align="center">
  <a href="https://suvamseth.github.io/F28379d_Inverter_Controller/">
    <img src="https://img.shields.io/badge/Interactive_3D_Viewer-FF6F00?style=for-the-badge&logo=webgl&logoColor=white" alt="Interactive 3D Viewer">
  </a>
  &nbsp;
  <a href="https://kicanvas.org/?github=https://github.com/suvamseth/F28379d_Inverter_Controller">
    <img src="https://img.shields.io/badge/Schematic_%26_PCB_in_KiCanvas-2EA44F?style=for-the-badge&logo=github&logoColor=white" alt="Inspect in KiCanvas">
  </a>
</p>
---

## Key Specifications

| Parameter | Specification |
| :--- | :--- |
| **Target Controller** | TI `LAUNCHXL-F28379D` (TMS320F28379D dual-core DSP) |
| **PCB Stackup** | 4-layer FR-4 |
| **Current Sensing** | `LEM LA 55-P` Hall-effect current transducers |
| **Voltage Sensing** | 3-phase isolated sensing (`R_in`, `Y_in`, `B_in`) using `AMC1304M25DW` |
| **Signal Conditioning** | `ADA4522-2` precision zero-drift op-amps |
| **Differential Interface** | `MAX3096` RS-422 / RS-485 receiver with logic-level shifting |
| **Power Architecture** | Isolated DC-DC (`HI-LINK VRB1205LD-10WR3`) + regulated logic rails |

---

## 🗂️ Repository Structure

<details open>
<summary><b>Project layout</b></summary>

```text
F28379d_Motor_Driver/
├── .github/workflows/kibot.yml           # Automated ERC, DRC, and fabrication build pipeline
├── config.kibot.yaml                     # KiBot recipe for Gerbers, BOM, iBOM, and PDFs
├── docs/                                 # Interactive 3D viewer, renders, and datasheets
├── F28379d_Motor_Driver.kicad_*          # Core KiCad 9 schematic, PCB, and project files
├── Power_supply_unit.kicad_sch           # Isolated power supply sub-sheet
└── LEM_LA_55P_Current_Sensing.kicad_sch  # Current sensing sub-sheet
```

</details>

---

## Getting Started

1. **Clone the repo**
   ```bash
   git clone https://github.com/suvamseth/F28379d_Inverter_Controller.git
   cd F28379d_Inverter_Controller
   ```
2. **Open the project** in [KiCad 9](https://www.kicad.org/) via `F28379d_Motor_Driver.kicad_pro`.
3. **Generate outputs locally** (optional; CI does this on every push):
   ```bash
   kibot -c config.kibot.yaml
   ```

> [!NOTE]
> Fabrication files (Gerbers, BOM, iBOM, PDFs) are built automatically by the **KiBot** GitHub Action. Check the latest workflow run for downloadable artifacts.

---

## Hardware Notes

<!-- TODO: fill in whatever applies -->
- **Pin mapping to LAUNCHXL headers:** `TODO`
- **Input voltage / current ranges:** `TODO`
- **Assembly notes:** `TODO`

---

## 📄 License

<!-- TODO: add a LICENSE file and name it here, e.g. CERN-OHL-P-2.0 for hardware -->
`TODO`

---

<p align="center">Designed by <a href="https://github.com/suvamseth">@suvamseth</a></p>