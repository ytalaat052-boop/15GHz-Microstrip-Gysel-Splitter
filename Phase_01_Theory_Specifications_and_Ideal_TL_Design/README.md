# Phase 01 - Theory, Specifications and Ideal TL Design

## Goal
Understand the Gysel power divider, derive its design equations, and synthesize the ideal transmission-line circuit at 15 GHz.

## Contents
1. **Why Gysel?** Unlike Wilkinson, the isolation resistors are connected to ground, so they can be placed on a heat-sinkable path and handle higher power. This matches the project constraint (grounded resistors only).
2. **Topology**
   - Input port splits into two λ/4 lines toward the two output ports.
   - Each output port connects to a λ/4 line ending at a grounded resistor.
   - The two resistor nodes are linked by a transmission line to close the ring (total ring length is 3λ/2).
3. **Design equations (equal split, Z0 = 50 Ω)** - *to be verified and derived by the team in this phase*
   - Input-to-output λ/4 arms: Z = √2·Z0 ≈ 70.7 Ω
   - Ring λ/4 sections: Z = Z0 = 50 Ω
   - Isolation resistors: R = Z0 = 50 Ω (each to ground)
4. **Even/odd-mode analysis** - include the derivation and the resulting S-parameters.
5. **Substrate selection** - table of candidate laminates and the reason for the choice.
6. **Initial synthesis** - line widths and λ/4 lengths at 15 GHz (use LineCalc).

## Deliverables
- [ ] Derivation of the design equations
- [ ] Substrate choice and stackup
- [ ] Calculated `W50`, `W70`, and `λ/4` length
- [ ] Block diagram / topology figure in `images/`
