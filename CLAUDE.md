# mppt-charger

@scripts/README.md

The toolchain reference above comes from the `scripts/` submodule. Project-specific notes
go below: what the boards are, decisions made, and anything that overrides the toolchain
defaults.

## Project notes

An MPPT battery charger built around an LMR33640 buck: VIN 6–30 V from a solar panel,
battery 1.2–5.2 V, 0–4 A, with one DAC and one op amp shared between an input-regulation
(MPPT) mode and a firmware-PID CC/CV mode. The spec and the task are in `PROMPT.md`.

- `hardware/mppt/`: the charger board. Schematic stage only so far; no PCB yet.
- The parts library (`lib/`, name `parts`) started empty: every part, passives included,
  is imported by LCSC number with `scripts/add_part.sh`.
