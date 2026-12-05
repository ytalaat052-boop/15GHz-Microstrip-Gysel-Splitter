# Phase 03 - Microstrip Schematic with Discontinuities

## Goal
Replace the ideal TLs with microstrip models and account for **all** discontinuities, as required by the project statement.

## Contents
- `MSUB` definition (substrate stackup from Phase 01).
- `MLIN` sections for every λ/4 line, using the calculated widths/lengths.
- Discontinuities included:
  - [ ] Input junction (`MTEE` or equivalent)
  - [ ] Output-side junctions
  - [ ] Bends (`MBEND` / mitered)
  - [ ] Width steps (`MSTEP`)
  - [ ] Resistor pads / gaps
  - [ ] Ground vias for the grounded resistors (`MVIA`) and their inductance
  - [ ] Port/connector feed lines
- Schematic-level S-parameter results and comparison against Phase 02.

## Deliverables
- [ ] Microstrip schematic screenshot in `images/`
- [ ] S-parameter plots in `images/`
- [ ] List of discontinuities and their effect on performance
