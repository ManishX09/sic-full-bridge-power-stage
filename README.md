# SiC Full-Bridge Power Stage

A 1200 V silicon carbide (SiC) MOSFET power stage with isolated gate drive, designed in Altium Designer and characterised on the bench as a semester project (EE4015). Four SiC MOSFETs form two half-bridge legs, which can be used as a full bridge.

**Status:** designed, built and tested at low bus voltage (20 to about 30 V). Full-voltage operation has not been tested yet; see [Results and open issues](#results-and-open-issues).

## Design

| Block | Parts |
|---|---|
| Power switches | 4 × Wolfspeed C3M0021120K (1200 V SiC MOSFET), arranged as two half-bridge legs |
| Gate drivers | 2 × Infineon 2EDB8259Y isolated dual-channel gate drivers |
| Gate supplies | 4 × Murata MGJ1 isolated +15 V / −5 V supplies |
| DC link | Electrolytic and film capacitors |
| Build | Multilayer PCB mounted on a heat sink |

The Altium project is called `fet class1`. The BOM is dated 08.11.2026.

## Test setup

Switching was measured with a Keysight DSO-X 2024A oscilloscope at a low bus voltage (20 to about 30 V), under three conditions:

1. 5 kHz, 2 µs dead time, no load
2. 50 kHz, 1 µs dead time, no load
3. 100 kHz, 1 µs dead time, 0.3 mH + 20 Ω load from the switch node to ground

Captured: gate-drive waveforms, dead time and switch-node waveforms.

## Results and open issues

- The stage switches correctly and the measured dead time matches the setting.
- With the R-L load there is a switch-node spike of about 50 V on a bus of about 30 V, ringing for roughly 1 µs, once per cycle on one edge.
- Likely cause: hard-switched turn-on of the high-side FET forcing the low-side body diode off, charging the output capacitance through the power-loop inductance. Probe ground-lead pickup may add to it.
- Planned mitigation, in order: shorter probe ground, slower high-side turn-on (separate on/off gate resistors), smaller power loop with local low-ESL decoupling, an RC snubber, checking Vgs on both FETs during the spike (Miller clamp if needed), and reviewing dead time.
- Target: keep overshoot to roughly 10 to 20 % of the bus before raising voltage or current.

## Repository layout

```
hardware/      Altium Designer project (schematic, PCB, BOM)
simulation/    Circuit simulation files for the gate-driver stage and test circuits
docs/          Semester project report (PDF)
```

## Not included

Manufacturer simulation models and libraries (for example the Infineon gate-driver and GaN device models) are not redistributed. Download them from the manufacturers' sites and place them in `simulation/` to run the simulations. Gerber and other fabrication outputs are not included; regenerate them from the Altium project with its output job.

## Tools

Altium Designer, LTspice, Keysight DSO-X 2024A oscilloscope.
