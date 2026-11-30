# mppt-charger

An MPPT battery charger (LMR33640 buck, 6–30 V solar input, 1.2–5.2 V battery, 0–4 A),
designed with [kicad-jlc-toolchain](https://github.com/ivano5342/kicad-jlc-toolchain),
which is mounted at `scripts/` as a submodule.

The design starts from the written spec in [PROMPT.md](PROMPT.md) and is built as a
smoke test of the toolchain: spec → part import → calculation check → generated schematic
→ ERC. It currently stops at the schematic stage.

```sh
git clone --recursive <this repo>
python scripts/gen_schematic.py hardware/mppt/design.py
bash scripts/erc.sh hardware/mppt/mppt.kicad_sch
```

See `scripts/README.md` for setup (KiCad 10, Git Bash, and a `.venv` for part import).
