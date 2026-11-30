# Prompt: MPPT charger feedback network (schematic stage)

The prompt below is the input for a smoke test of the toolchain in `scripts/`: one circuit
taken from a written spec through part import, a calculation check, schematic generation
and ERC. It stops at the schematic for review; there is no layout yet.

---

Design the analog feedback network for an MPPT battery charger built on an LMR33640 buck
regulator, and capture it as the schematic of board `hardware/mppt/` with the toolchain in
`scripts/` (see `CLAUDE.md`). Stop when the schematic passes ERC.

## Fixed hardware

- **Buck:** LMR33640, 1 MHz switching, FB reference 1.0 V. Pick the variant from the
  datasheet: it fixes switching frequency and PFM vs forced-PWM. State which one you chose
  and why (see requirement 3).
- **Power stage:** L = 3.3 µH, effective COUT = 20 µF, effective CIN = 15 µF (after DC
  bias derating; choose the capacitors that give these values and show the derating).
- **Current sense:** INA199A2 (gain 100 V/V) on a 5 mΩ shunt, high side, between COUT and
  the battery. Its output goes to an MCU ADC.
- **Control:** exactly one 13-bit DAC (0–3.3 V) and exactly one single-channel op amp.
  Switch modes only with one SPDT analog switch IC and/or small-signal MOSFETs.
- **Rails:** VIN, and a 3.3 V rail that is always present while the MCU runs. If the op amp,
  switch or INA199 needs anything else, say so and derive it on this board.
- **MCU interface (connector, not on this board):** DAC output, mode-select GPIO
  (`MODE`), and ADC inputs for VIN (divided), the INA199 output and VBAT (divided), all
  0–3.3 V.

## Operating ranges

- VIN 6–30 V from a solar panel, modeled as Voc 30 V, Vmp 24 V, Imp 1 A.
- VBAT 1.2–5.2 V; the battery is modeled as a voltage source behind 50 mΩ of total path
  resistance. With no battery fitted, the load is resistive, 1.3 Ω to open circuit.
- Charge current 0–4 A.

## Modes

- **Mode A, input regulation (MPPT):** the analog loop, built around the op amp, holds VIN
  at a target set by the DAC. Output current is not regulated. Output voltage is limited
  only by the hardware clamp (requirement 2); battery-specific CV is not enforced in this
  mode.
- **Mode B, CC/CV:** the DAC sets VOUT directly through the resistor summing network. The
  firmware reads the INA199 and runs a PID loop on the DAC code to hold the charge
  current; CV is the firmware capping the DAC at the battery's voltage setpoint. There is
  no hardware current loop.
- `MODE` low or high-Z (MCU in reset) selects **Mode B**, so a reset with DAC = 0 V gives the
  lowest VOUT (requirement 4). In Mode A, DAC = 0 V would ask for VIN = 0, which is maximum
  power draw.

## Hard requirements

1. VOUT is set by a resistor summing network into FB.
2. VOUT ≤ 5.4 V by hardware for every DAC code, both switch states and either op-amp
   output rail, including MCU reset and a high-Z DAC.
3. For every VBAT from 1.2 to 5.2 V there is a DAC code that gives zero charge current,
   without the buck sinking current from the battery. Explain the mechanism.
4. Fail-safe: DAC = 0 V, DAC high-Z or `MODE` high-Z gives the lowest VOUT the network can
   produce, so charge current is zero or as low as it gets.
5. Loop stability: the outer loop (Mode A) crosses over at no more than 1/10 of the
   LMR33640's own loop crossover, with at least 45° phase margin over the VIN, VBAT and
   load ranges above. Mode B adds no analog loop; check that the summing network does not
   upset the buck's own loop (FB node impedance, any feedforward capacitor).
6. Worst case, with 1 % resistors and datasheet offsets and reference tolerances:
   - VOUT(DAC) error within ±2 % across 1.2–5.2 V
   - Mode B charge-current step no larger than 20 mA per DAC LSB at the 50 mΩ path
     resistance
   - Mode A VIN regulation within ±1 % of target
7. Every part has an LCSC number. Prefer JLC basic parts, then extended.

## Address explicitly

- LMR33640 minimum on-time at 30 V → 1.2 V (duty about 4 % at 1 MHz): what happens, and
  is it acceptable?
- How the op amp drives the FB node (it sits at 1.0 V): output swing, injection
  direction, saturation and wind-up when the loop cannot regulate, and recovery time.
- INA199 output near 0 A (swing to GND, offset): how close to 0 A the firmware can resolve.
- The analog switch: supply, on-resistance and leakage into high-impedance divider nodes,
  and the glitch on a mode change.
- Battery back-feed into VIN through the buck when VIN falls below VBAT.

## Workflow

1. **Architecture first, then stop for my review.** A text block diagram, which nodes the
   switch selects, the equations for VOUT(DAC) and VIN target(DAC), chosen values rounded
   to E96, a worst-case corner table, and every assumption. Ask before downloading
   datasheets (`scripts/get_datasheet.py`) and cite the pages you use.
2. **Calculation check:** `hardware/mppt/calc.py`, runnable with any Python 3 plus numpy.
   It recomputes the network from datasheet constants and prints a pass/fail table for
   requirements 2, 3, 4 and 6 at the tolerance corners, and the Mode A loop gain (crossover
   and phase margin) for requirement 5.
3. **Parts:** set up `.venv` per `scripts/README.md` if it is missing. List the LCSC
   numbers to import (the library starts empty, passives included) and ask before running
   `scripts/add_part.sh`. Check each imported footprint against the datasheet land
   pattern. `gen_schematic.py` cannot use derived (`extends`) symbols or rotate symbols,
   so pick parts whose imported symbols work with it.
4. **Schematic:** `hardware/mppt/design.py` (format in `scripts/gen_schematic.py`), with
   datasheet citations and the key equations in `NOTES`. Include the buck's own support
   parts (input/output caps, bootstrap, EN/UVLO, PG if used) and an MCU interface
   connector. Generate with `python scripts/gen_schematic.py hardware/mppt/design.py`
   and run `bash scripts/erc.sh hardware/mppt/mppt.kicad_sch` until it reports 0 errors.
   Triage every warning as must-fix or intentional, with a one-line reason.
5. **Write-up:** `hardware/mppt/NOTES.md` with the rationale, `calc.py` output, ERC
   result, and open risks. Then stop: no PCB, placement or routing.
