<p align="center">
  <a href="README.md">Русский</a> | <b>English</b> | <a href="README.de.md">Deutsch</a>
</p>

# 4-Element Printed Yagi-Uda Antenna for 868 MHz (FR-4)

Compact directional 4-element printed Yagi-Uda antenna for the **868 MHz** ISM band fabricated on standard **FR-4 (1.6 mm)** substrate. This repository contains the preserved **CST Studio Suite** simulation plots, manufacturing **Gerber files** (exported from Altium Designer 25.8.1), and measurement photos of the fabricated prototype tested with a **NanoVNA**.

> **Note on archived files:** the original source project files (`.cst`, `.xmcd`, `.pcbdoc`) were lost over time, so only the surviving simulation plots, Gerber files, and prototype measurements are published here. A ready-to-use Gerber archive is also attached to [release v1.0.0](https://github.com/ilyakorni/yagi-uda-868mhz/releases/tag/v1.0.0).

## Contents

- [Repository Structure](#repository-structure)
- [Geometry and PCB Specifications](#geometry-and-pcb-specifications)
- [Manufacturing Caveat (Important)](#manufacturing-caveat-important)
- [Simulation Results (CST Studio Suite)](#simulation-results-cst-studio-suite)
- [CST Studio vs. NanoVNA Measurement](#cst-studio-vs-nanovna-measurement)
- [Prototype Photos](#prototype-photos)
- [License](#license)

## Repository Structure

```text
├── .gitignore
├── LICENSE                          # CERN-OHL-P v2.0
├── README.md                        # Russian documentation
├── README.en.md                     # English documentation
├── README.de.md                     # German documentation
├── cad/
│   └── gerber/                      # Manufacturing Gerber files (Altium Designer 25.8.1)
│       ├── Yagi_Copper_Signal_Top.gbr
│       ├── Yagi_Copper_Signal_Bot.gbr  # Empty (intended as bare FR-4 bottom)
│       ├── Yagi_Legend_Top.gbr
│       ├── Yagi_Legend_Bot.gbr
│       ├── Yagi_Paste_Top.gbr
│       ├── Yagi_Paste_Bot.gbr
│       ├── Yagi_Profile.gbr
│       ├── Yagi_Soldermask_Top.gbr
│       └── Yagi_Soldermask_Bot.gbr
└── docs/
    └── images/                      # CST plots, layer previews, and prototype photos
```

## Geometry and PCB Specifications

Fabrication parameters from the PCB order specification:

| Parameter | Value |
|---|---|
| Board dimensions | `142 × 209.1 mm` |
| Substrate material | `FR-4`, `1.6 mm` thick |
| Copper weight | `1 oz` |
| Surface finish | `HASL` |
| Soldermask | None |
| Silkscreen (per order) | `White` |
| Mounting | 2 mounting tabs with holes on the reflector side |

Exact copper element dimensions extracted from `cad/gerber/Yagi_Copper_Signal_Top.gbr`:

| Element | Length (mm) | Width (mm) | Note |
|---|---|---|---|
| Reflector | `140.00` | `2.01` | Solid parasitic element |
| Driven dipole (left arm) | `61.24` | `1.60` | Feed gap `~0.99 mm` |
| Driven dipole (right arm) | `60.25` | `1.60` | Direct coax feed solder |
| Director 1 | `122.48` | `1.60` | Parasitic element |
| Director 2 | `122.48` | `1.60` | Parasitic element |

<p align="center">
  <img src="docs/images/pcb_layout_top_preview.png" alt="PCB top layer preview" width="320">
  &nbsp;&nbsp;
  <img src="docs/images/pcb_layout_bottom_preview.png" alt="PCB bottom layer preview" width="320">
</p>

## Manufacturing Caveat (Important)

> **Warning:** the antenna was designed as a **single-sided board** (bare FR-4 dielectric on the bottom) — `Yagi_Copper_Signal_Bot.gbr` is completely empty. However, the order was processed as a 2-layer board with `Soldermask: None`, and the manufacturer misunderstood the request and delivered boards with a solid **exposed tinned copper plane on the bottom side** (visible in the bottom layer preview above).
>
> That unintended bottom copper layer had to be carefully scraped off manually with a scalpel prior to testing. If ordering these boards again, explicitly specify **1 layer / single-sided, bare FR-4 bottom side (no copper on bottom)**.

## Simulation Results (CST Studio Suite)

3D model of the 4-element printed Yagi-Uda antenna in CST Studio Suite with a discrete port feeding the driven dipole gap:

<p align="center">
  <img src="docs/images/yagi_3d_model_cst.png" alt="3D model of the 868 MHz Yagi-Uda antenna in CST Studio Suite" width="760">
</p>

Frequency sweeps across 700–1000 MHz (`S1,1`, `VSWR`, input impedance `Z1,1`):

<p align="center">
  <img src="docs/images/s11_simulation.png" alt="Simulated S1,1 magnitude in CST" width="760"><br>
  <img src="docs/images/vswr_simulation.png" alt="Simulated VSWR in CST" width="760"><br>
  <img src="docs/images/impedance_simulation.png" alt="Simulated input impedance Z1,1 in CST" width="760">
</p>

Far-field radiation pattern at **868 MHz**:

| Parameter (Farfield @ 868 MHz) | Value |
|---|---|
| Radiation efficiency (`Rad. Effic.`) | `0.7293` (`72.9%`) |
| Total efficiency (`Tot. Effic.`) | `0.6644` (`66.4%`) |
| Max electric field (`Emax`, `r = 40000 m`) | `0.0003480 V/m` |
| Main lobe direction (`Phi = 90°`) | `90.0°` |
| Angular width (`-3 dB`) | `68.7°` |
| Side lobe level (`SLL`) | `-11.0 dB` |

<p align="center">
  <img src="docs/images/farfield_3d_868mhz.png" alt="3D far-field E-Field radiation pattern at 868 MHz" width="760"><br>
  <img src="docs/images/farfield_polar_phi90_868mhz.png" alt="Polar far-field E-Field pattern at 868 MHz (Phi=90°)" width="680">
</p>

## CST Studio vs. NanoVNA Measurement

At **869.08 MHz**, the simulated and measured input characteristics show very close agreement:

| Parameter | CST Studio (`869.08 MHz`) | NanoVNA (`869.075 MHz`) |
|---|---|---|
| VSWR | `1.864` | `1.780` |
| `Re(Z1,1)` (Ω) | `28.85` | `30.49` |
| `Im(Z1,1)` (Ω) | `-11.43` | `-11.86` |
| `S1,1` (dB) | `-10.41` | — *(screen shows SWR and Smith chart)* |

<p align="center">
  <img src="docs/images/nanovna_s11_869mhz.jpg" alt="NanoVNA measurement of the antenna at 869.075 MHz" width="680">
</p>

## Prototype Photos

Fabricated PCB (after removing the unwanted bottom copper layer and soldering the coax feed) and outdoor test mounting on a polypropylene pipe mast:

<p align="center">
  <img src="docs/images/pcb_fabricated_front.jpg" alt="Fabricated 868 MHz Yagi-Uda PCB prototype" width="420">
  &nbsp;&nbsp;
  <img src="docs/images/antenna_outdoor_mast.jpg" alt="Antenna mounted on an outdoor polypropylene mast" width="420">
</p>

## License

This project is licensed under the **CERN Open Hardware Licence Version 2 - Permissive (`CERN-OHL-P-2.0`)**. See the [LICENSE](LICENSE) file for the full text.
