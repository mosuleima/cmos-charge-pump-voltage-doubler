# 180nm CMOS Charge-Pump Voltage Doubler

A charge-pump voltage doubler (1.2 V in, 2.4 V target out) designed in a 180nm CMOS process with Cadence Virtuoso. I took it from transistor-level schematic through full-custom layout, DRC/LVS, parasitic extraction and post-layout simulation.

**Results at a glance:** LVS clean with 0 DRC violations. Post-layout: 2.07 V out from 1.2 V at 73% efficiency, 10.5 mV ripple. I led the schematic design and simulations.

Technion VLSI Lab project (Project B), Jan to Jun 2025. Two-person team: me and my teammate Salah.
The design ended at post-layout simulation. It was not fabricated.

![Block diagram](images/block-diagram.png)

## My role

- Led the schematic design and the simulations.
- Designed the non-overlapping clock generator, the level shifter, the N-well max-voltage selector (floating N-well) and the comparator-based output control.
- Shared the layout and the DRC fixes with Salah.

## Specification

| Parameter | Value |
|---|---|
| Process | 180nm CMOS (Tower) |
| Input voltage | 1.2 V |
| Target output voltage | 2.4 V |
| Switching frequency | 100 kHz |
| Temperature range | -40 °C to 85 °C |

## Design flow

1. Ideal model in LTspice to check the equations: output voltage, ripple and efficiency.
2. Transistor-level schematic in Virtuoso. Real switches brought new problems: threshold voltage, body effect and switching losses.
3. Added the blocks that fix them:
   - **Non-overlapping clock generator** so the two phases never conduct at the same time.
   - **Level shifter** to drive the switch gates above Vin and get past the Vth limit.
   - **Floating N-well (max-voltage selector)** so the PMOS body always sits at the highest voltage. This cuts body effect and prevents latch-up.
4. Transient, DC and parametric sweeps (switching frequency, switch on-resistance, pump capacitor) to trade output voltage, efficiency and ripple.
5. Full-custom layout of every block, then DRC and LVS until clean.
6. Parasitic extraction (Quantus/Assura) and post-layout simulation of the extracted view.

![Full schematic in Virtuoso](images/full-schematic.png)

## Layout and verification

Level shifter layout:

![Level shifter layout](images/level-shifter-layout.png)

Full layout with the final LVS run: schematic and layout match, 0 net/device/pin/parameter mismatches, 0 DRC violations.

![Full layout with LVS result](images/full-layout-lvs.png)

## Results

| | Theoretical | Ideal switches | Pre-layout (transistors) | Post-layout (PEX) |
|---|---|---|---|---|
| Output voltage | 2.18 V | 2.20 V | 2.09 V | 2.07 V |
| Output current | 220 mA | 218 mA | 40 mA* | 36 mA |
| Efficiency | 91% | 94.7% | 81% | 73% |
| Output ripple | 24.4 mV | 22 mV | 10.8 mV | 10.5 mV |

\* For the transistor-level runs the load resistor was changed from 10 Ω to 48 Ω.

Output voltage, transistor-level transient simulation:

![Output voltage](images/output-voltage.png)

**Where the efficiency went.** Going from ideal switches (94.7%) to transistors (81%) cost on-resistance and switching losses. Going from pre-layout to post-layout (73%) cost the parasitic resistance of the pump capacitors and routing. We estimated this at 8 to 12% extra loss depending on load and frequency.

## What I learned

- A design that works with ideal switches still needs level shifting, clean non-overlapping phases and correct body biasing before it works with real transistors.
- Parasitics matter early. Capacitor ESR and routing resistance should be in the sizing, not discovered after extraction.
- How to run the full custom flow end to end: schematic, layout, DRC, LVS, PEX, post-layout simulation.

## Tools

Cadence Virtuoso (schematic, layout, Spectre, DRC/LVS, Quantus/Assura PEX), LTspice.
