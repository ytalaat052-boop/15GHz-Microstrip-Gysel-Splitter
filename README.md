# 15 GHz Equal-Split Microstrip Gysel Power Splitter (Keysight ADS)

Complete end-to-end RF/Microwave design of a **15 GHz Equal-Split Gysel Power Divider** (Z0 = 50 Ω) with **grounded isolation resistors**: ideal transmission-line (TL) design, microstrip implementation accounting for all discontinuities (junctions, bends, steps, resistor pads, ground vias), full-wave EM co-simulation, and an **ideal-TL vs. microstrip performance comparison**.

> Course project - **EECG351**, Group #12 - Faculty of Engineering, Cairo University
> Supervisor: Dr. Islam A. Eshrah

---

## Project Specifications

| Requirement | Target |
| --- | --- |
| Operating frequency | 15 GHz |
| Input and output matching | S11, S22, S33 below -15 dB (TBD by team) |
| Isolation between output ports | S23 below -20 dB (TBD by team) |
| Power division ratio | Equal split: S21 = S31 ≈ -3 dB |
| Resistors | Grounded only (a floating resistor, as in Wilkinson, is not allowed) |
| Deliverable | Compare ideal TL circuit vs. microstrip implementation with results and comments |

---

## Final Performance Summary (at 15.000 GHz)

> Fill in after Phase 04. Keep both columns so the comparison is visible at a glance.

| Parameter | Ideal TL | Microstrip (EM) | Target |
| --- | --- | --- | --- |
| Input Return Loss `dB(S(1,1))` | TBD | TBD | < -15 dB |
| Output Return Loss `dB(S(2,2))` | TBD | TBD | < -15 dB |
| Port-to-Port Isolation `dB(S(2,3))` | TBD | TBD | < -20 dB |
| Insertion Loss `S(2,1)` / `S(3,1)` | TBD | TBD | ~ -3 dB |
| Phase Balance `Phase(S(2,1))` / `Phase(S(3,1))` | TBD | TBD | ~ 0° imbalance |
| Final Dimensions | - | `W50 = TBD`, `W70 = TBD`, `L(λ/4) = TBD` | - |

---

## Substrate Stackup

> TBD: confirm the substrate with the instructor/team. At 15 GHz a thin, low-loss laminate is recommended (the line widths and via inductance become critical).

- **Material:** TBD
- **Dielectric Thickness (H):** TBD
- **Relative Permittivity (Dk):** TBD
- **Copper Cladding (T):** TBD
- **Loss Tangent (tan δ):** TBD
- **Ground Plane:** Full bottom copper plane, with plated vias for the grounded resistors

---

## Repository Structure (Organized by Engineering Phase)

Each phase folder contains a **`README.md`** with a quick summary, and all corresponding **simulation plots, layouts, and screenshots** inside its `images/` directory. (Optionally add a detailed Word report `.docx` per phase.)

| Phase | Folder | What Was Accomplished |
| --- | --- | --- |
| **01** | [`Phase_01_Theory_Specifications_and_Ideal_TL_Design`](Phase_01_Theory_Specifications_and_Ideal_TL_Design) | Gysel divider theory (even/odd-mode), governing equations, why grounded resistors, substrate selection, and ideal TL synthesis. |
| **02** | [`Phase_02_Ideal_TL_Schematic_Simulation`](Phase_02_Ideal_TL_Schematic_Simulation) | Ideal TL schematic in ADS, S-parameter sweep, baseline results, and bandwidth observations. |
| **03** | [`Phase_03_Microstrip_Schematic_with_Discontinuities`](Phase_03_Microstrip_Schematic_with_Discontinuities) | Conversion to microstrip (MLIN/MSUB), adding tees, bends, steps, resistor pads and via models; schematic-level results. |
| **04** | [`Phase_04_EM_CoSimulation_Retuning_and_Ideal_vs_Microstrip_Comparison`](Phase_04_EM_CoSimulation_Retuning_and_Ideal_vs_Microstrip_Comparison) | Momentum EM co-simulation, iterative retuning (V1 → V2 → ...), and the final ideal-vs-microstrip comparison with comments. |
| **05** | [`Phase_05_Final_Layout_and_Fabrication_Export`](Phase_05_Final_Layout_and_Fabrication_Export) | Final layout cleanup, connector/resistor placement, clearance checks, Gerber/DXF export, and BOM. |

Other folders:

- [`ADS_Workspace`](ADS_Workspace) - the ADS workspace/archive (`.7zads`) so anyone can reopen the project.
- [`Fabrication_Files`](Fabrication_Files) - final Gerber and DXF files.

---

## Quick Fabrication Checklist

- **Gerber Files:** top copper + board outline, RS-274X, `mm`.
- **DXF File:** AutoCAD DXF, `mm`, paths as polygons (for CNC milling, if used).
- **BOM:** 3× 50 Ω SMA connectors + 2× grounded isolation resistors (value/package TBD) + ground vias.

---

## Team

| Name | ID |
| --- | --- |
| TBD | TBD |
