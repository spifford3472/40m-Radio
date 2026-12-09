# Module 1 — DC Power Distribution: Review Draft (Rev A)

**Date:** 2026-12-09  
**Status:** Functional schematic for review only — NOT a wiring/build drawing. Untested.

## Page 1 — Functional power paths

```text
J1 DC INPUT       F1 + S1             Q1 REVERSE          OV + OC PROTECTION        TP1 MAIN BUS
Powerpole         Glass fuse          P-MOSFET           Fault cutoff/latch       Protected DC
12.8V battery     Power switch        Ideal-diode         Reset circuit TBD        nominal 12–14V
or 13.8V PSU      ratings TBD         Gate clamp TBD     Thresholds TBD           Measure here
    |                  |                  |                     |                      |
    +------------------+------------------+---------------------+----------------------+
                                                                                         |
                          +------------------------------+-------------------------------+
                          |                              |                               |
                      PA BRANCH                    ANALOG VFO BRANCH                DIGITAL BRANCH
                      Fuse/filter                  Quiet 9V linear regulator        5V regulator/filter
                      Bulk + ceramic bypass        Input/output decoupling          3.3V regulator from 5V
                      TP2: raw filtered DC         TP3: 9.0V                      TP4: 5.0V; TP5: 3.3V
                      Load budget TBD              Load budget TBD                  Load budget TBD
```

**Star return / ground:** Separate dedicated PA, VFO and digital return wires to a common star-ground node near input negative. Do not daisy-chain PA current through VFO return.

**Battery monitor (sense only):** Comparator-controlled low-voltage LED; proposed threshold around 12.4V, still to be reviewed for LiFePO4. Add hysteresis. Indicator must not interrupt PA supply.

**Meter/test provisions:** Select analog meter range and shunt later. Include a safe current measurement method. Never connect an ammeter directly across the supply.

**Unresolved items:** Exact Q1 wiring/orientation and gate clamp, overvoltage/overcurrent cutoff, fuse ratings, regulator pinouts, component values, thermal dissipation, and load budgets.

## Page 2 — How to read this drawing

1. **Follow the power.** J1 receives DC from battery or bench supply. F1 and S1 fuse and switch the positive feed.
2. **Reverse polarity.** Q1 is intended to block accidental reversed input. Verify MOSFET orientation and gate protection before wiring or ordering.
3. **Overvoltage/overcurrent.** A separate cutoff stage protects against abnormal voltage or current. Threshold, limit, restart behavior and dissipation remain open.
4. **Three branches.** PA gets filtered raw DC; VFO gets quiet regulated 9V; optional digital electronics get 5V and 3.3V. Prevent digital switching noise reaching VFO.
5. **Star ground.** Return high-current PA and low-noise oscillator currents separately to one grounding point.
6. **Test points.** TP1 protected input; TP2 PA; TP3 9V; TP4 5V; TP5 3.3V. Test unloaded and with dummy loads before attaching radio stages.
7. **Low-battery LED.** Proposed 12.4V threshold needs review for selected LiFePO4 pack and load.
8. **Design gate before purchase.** Specify current budgets, protection thresholds, regulator choices, thermal checks and full component-level schematic. Do not build from this conceptual diagram.

**Validation:** No component-level electrical validation or bench testing has been performed.

**Companion artifact:** A two-page printable PDF was generated in the ChatGPT conversation on 2026-12-09. This Markdown is a persistent project copy of its content; the PDF itself is not yet stored in GitHub.
