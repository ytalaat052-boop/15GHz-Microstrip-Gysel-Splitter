# Phase 04 - EM Co-Simulation, Retuning and Ideal vs. Microstrip Comparison

## Goal
Move from the schematic to the layout, run full-wave EM (Momentum) co-simulation, retune the dimensions, and produce the final comparison.

## Contents
- Layout generation and port setup (3 ports).
- Baseline EM results (`V1`) and diagnosis (Smith chart, resonance shift).
- Iterative retuning (`V1` → `V2` → ...), with the parameter changed and the reason for each version.
- **Final comparison: Ideal TL vs. Microstrip (EM)**
  - Comparison table (same layout as the main README)
  - Overlay plots of S11, S23, S21/S31, phase
  - Comments: sources of deviation (junction parasitics, via inductance, pad capacitance, copper/dielectric loss, frequency shift)
- Lock the final version.

## Deliverables
- [ ] Version comparison table and chart
- [ ] Ideal vs. microstrip overlay plots in `images/`
- [ ] Written comments supporting the comparison
