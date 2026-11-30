# MPPT charger feedback network: architecture (for review)

Step 1 of `PROMPT.md`. Nothing is imported or drawn yet. Numbers come from scratch scripts that
will become `calc.py` in step 2. Datasheets are in `docs/datasheets/` (index in `index.csv`):

| Ref | Part | Document |
|---|---|---|
| [LMR] | LMR33640 (C2836966, same die as C1852154) | TI ZHCSKF5C, Nov 2020 |
| [OPA] | OPA333 (C30878) | TI ZHCSGL8E, Dec 2015 |
| [SW] | TS5A3159A (C128405) | TI SCDS200E, Nov 2015 |
| [INA] | INA199A2 (C131913) | TI ZHCS912G, Feb 2017 |

## 1. Buck variant

**LMR33640DDDA (LCSC C1852154): 1000 kHz, auto mode.** The device comparison table
([LMR] §5, p.3) lists only two options: ADDA at 400 kHz and DDDA at 1000 kHz. Both are auto mode
(PFM with diode emulation at light load, [LMR] §8.4.1), and neither has a forced-PWM option.
DDDA is the one that matches the 1 MHz power stage (L = 3.3 µH).

Auto mode is what makes requirement 3 work. When the setpoint is below VBAT, FB sits above VREF
and the device stops switching, so it never runs the inductor current negative the way FPWM
would. See §6.

Constants used ([LMR] §7.5–7.7, pp.6–8):

| Constant | Value |
|---|---|
| VFB | 0.985 / 1.000 / 1.015 V |
| IFB | ≤ 50 nA |
| fSW | 860–1140 kHz |
| tON-min | 75 typ, 108 max ns |
| High-side current limit | 4.8–6.2 A |
| Valley current limit | 3.9–5.0 A |
| Zero-current detector threshold IZC | −0.106 A |
| Hiccup trip | FB < 0.4 V |
| EN rising threshold | 1.20–1.26 V |
| Internal VIN UVLO | 3.8 V |

## 2. Block diagram

```
 PANEL ── VIN ──┬── CIN (15 µF eff) ── LMR33640DDDA ── SW ── L 3.3 µH ── VOUT ── COUT (20 µF eff)
                │                      EN ◄── +3V3 divider                │
                │                      FB ◄── summing network (below)      ├── RSH 5 mΩ ── BAT+
                │                                                         │   INA199A2 (3V3) → ISNS
                └── Rva 158k ── VT ── Rvb 21.5k ──┐                       └── VBAT ADC divider

                                     VOUT
                                      │ Rt 24.9k
           Vo ──── Ri 17.4k ──────────┼──────────── FB  (LMR33640 pin, regulated at VFB)
                                      │ Rb 8.66k          │
                                     GND                  NC ─┐
                                                              ├─ COM ── U2(+)    U1 = TS5A3159A SPDT
                                     DAC ────────────────  NO ─┘                  IN = MODE (H → NO)

           DAC ── Ra 27.4k ─────────────┬── N = U2(−)       U2 = OPA333 on +3V3, output Vo
           Vo ─── Rf1 10k ── Y ─ Rf2 20k ┤
           Vo ─── Rz ─── Ci ─────────────┤                  QA: Y  → GND, gate MODE   (on in A)
           VT ─── Rvb 21.5k ─────────────┘                  QB: VT → GND, gate MODEn  (on in B)
                                                            QI: MODE → MODEn inverter, 100k to 3V3
           Pull-downs: DAC 100k, MODE 100k  (MCU in reset → Mode B, DAC = 0)
```

## 3. What the switches select

| | MODE | U2(+) (SPDT) | QA (Y) | QB (VT) | What U2 does |
|---|---|---|---|---|---|
| **A** (MPPT) | high | DAC (NO) | on: Y = GND | off | PI integrator comparing VIN (through Rva + Rvb) against DAC |
| **B** (CC/CV) | low or high-Z | FB (NC) | off: Rf1 + Rf2 is the feedback | on: VT = GND, Rvb goes to ground | Inverting amplifier of DAC, referenced to the FB pin |

There are two ideas behind this:

- **Mode B references U2 to the FB pin.** This cancels most of the ±1.5 % VFB tolerance from
  VOUT(DAC); r below is the VFB coefficient that remains. It also inverts the DAC, so DAC = 0 V
  drives Vo to its upper rail, which is the lowest VOUT.
- **The MOSFETs short nodes to ground and never pass an analog signal.** Their gates are driven
  with the full 3.3 V, and the drains stay above 0 V so the body diodes never conduct. Their
  on-state errors fall into ratios that are calibrated anyway. The SPDT, whose analog range is
  0 to V+, handles the one signal that needs a real analog switch.

## 4. Equations

Let ρ = Rt/Rb, k = Rt/Ri, Rf = Rf1 + Rf2, a = Rf/Ra and c = 1 + a + Rf/Rvb.

**FB network, both modes.** With FB in regulation:

VOUT = VFB·(1 + ρ + k) − k·Vo

- Clamp: Vo ≥ 0 V gives **VOUT ≤ VFB·(1 + ρ + k) = 5.306 V nominal.** This holds for every DAC
  code, mode, MOSFET state and op-amp state, because nothing else connects to FB except the
  op-amp (+) input in Mode B, which is high-Z.

**Mode B.**

- Vo = c·FB − a·DAC
- VOUT = r·VFB + G·DAC, where r = 1 + ρ − k(c − 1) = 0.312 and G = k·a = 1.567
- 1.2 V needs DAC = 0.567 V, and 5.2 V needs DAC = 3.120 V.
- DAC = 0 V gives Vo = 3.49 V, which saturates at about 3.23 V. That gives VOUT = 0.60–0.77 V,
  the lowest the network can produce.

**Mode A.** The integrator forces N = DAC, so Ra carries no current and VIN·(…) = DAC/Rf2:

- **VIN target = K_A·DAC, where K_A = 1 + (Rva + Rvb)/Rf2 = 9.975.**
  6 V needs DAC = 0.60 V, and 30 V needs 3.01 V.
- The target is ratiometric to the DAC alone; VFB and the 3.3 V rail don't enter it.
- Compensator: Vo = −(Rz + 1/(s·Ci))/(Rva + Rvb) · vin, a PI. Ci and Rz are set in calc.py;
  preliminary values are Ci ≈ 33 nF and Rz ≈ 7 kΩ.

**Chosen values** (E96, **0.1 %** for the eight network resistors; see §5):

| Rt | Rb | Ri | Ra | Rf1 | Rf2 | Rvb | Rva |
|---|---|---|---|---|---|---|---|
| 24.9k | 8.66k | 17.4k | 27.4k | 10.0k | 20.0k | 21.5k | 158k |

The FB network is low-impedance on purpose: Rt = 24.9k, where the datasheet recommends
100k ([LMR] §9.2.2.2). The 50 nA FB pin current and the 50 nA switch leakage both flow through
Rt, and at 100k they cost about 0.8 % at 1.2 V. The price is a 155 µA drain from the battery
through Rt + Rb whenever VOUT ≈ VBAT.

## 5. Worst-case corner table

The sweep is exhaustive over 2¹³ corners:

- each resistor at ±tolerance
- VFB 0.985 / 1.015 V
- DAC offset ±2 mV and gain ±0.25 %
- OPA333 VOS ±10 µV and IB ±200 pA
- IFB and switch leakage ±50 nA
- MOSFET off-leakage ±100 nA
- OPA333 swing 70 mV from either rail

DAC codes come from the nominal transfer, with no per-board calibration. Clipping at the top
counts as error.

| Requirement | Target | 0.1 % resistors | 1 % resistors |
|---|---|---|---|
| 2: VOUT clamp (Vo = 0) | ≤ 5.40 V | 5.218–5.395 V ✓ | 5.143–**5.474 V ✗** |
| 3/4: VOUT at DAC = 0 or high-Z | < 1.2 V, lowest | 0.60–0.77 V (Vo at upper rail) ✓ | 0.54–0.83 V ✓ |
| 6a: VOUT error at 1.2 V | ±2 % | −1.89 / +1.88 % ✓ (tight) | ±10.3 % ✗ |
| 6a: at 2.0 V | ±2 % | ±1.17 % ✓ | ±5.6 % ✗ |
| 6a: at 3.0 V | ±2 % | ±0.86 % ✓ | ±3.8 % ✗ |
| 6a: at 4.0 / 5.0 V | ±2 % | ±0.72 % ✓ | ±3.1 / 3.3 % ✗ |
| 6a: at 5.2 V | ±2 % | −1.57 / +0.70 % ✓ (op amp near the rail) | ±3.3 % ✗ |
| 6b: VOUT per LSB at 50 mΩ | ≤ 20 mA | 0.63 mV → **12.6 mA** ✓ | same ✓ |
| 6c: VIN at 6 V target | ±1 % | **−1.29** / +0.77 % ✗ | −2.9 / +2.4 % ✗ |
| 6c: VIN at 12 V | ±1 % | −0.86 / +0.59 % ✓ | ✗ |
| 6c: VIN at 24 / 30 V | ±1 % | ≤ 0.64 % ✓ | ✗ |

**The spec's 1 % resistors cannot meet requirements 2 and 6 with any passive summing network.**

- The clamp must sit in 5.2·0.98 … 5.4 V, a window of ±1.9 %. VFB alone uses ±1.5 % of it.
- At 1.2 V, the output is a difference of two terms near 5.3 V and 4.1 V, so ratio errors
  are magnified about 4×.
- 0.1 % parts on the eight network resistors fix both.

Mode A misses ±1 % at the very bottom of the VIN range because of my DAC and MOSFET-leakage
assumptions: 20 mV, 16 mV and 0.25 % at 6 V. It passes from about 8 V upward. Resistor TCR is not
in the corners yet; calc.py will add a ratio-TCR term.

## 6. Requirement 3 mechanism

1. A DAC code sets VOUT below VBAT. DAC = 0 gives 0.60–0.77 V, below any VBAT ≥ 1.2 V, and any
   code under the VBAT-matching code also works.
2. The battery holds VOUT, and so FB, above the regulation point.
3. In auto mode the LMR33640 skips pulses: no high-side pulse means no inductor current. It
   cannot sink, because diode emulation turns the low-side FET off near zero current
   (IZC = −0.1 A, [LMR] §7.5), and there is no FPWM mode.

Two residual effects remain:

- **Bootstrap refresh.** When CBOOT drops below 2.2 V the low-side FET turns on briefly
  ([LMR] §7.5, note 3). With VOUT = VBAT, each refresh builds a small negative inductor current,
  which goes back to VIN. It is µA-level on average; I'll quantify it in calc.py.
- **Static drain** with the buck idle: about 155 µA into Rt + Rb, plus 56 µA of INA199 bias
  while it is powered.

## 7. Requirement 5, preliminary

**Buck crossover.** Inverting datasheet eq. 9 ([LMR] p.23) gives f_c ≈ 120·β/(2π·COUT):
58 kHz for TI's 5 V / 66 µF design. With our 20 µF that formula would give more than 200 kHz,
which I don't trust for a 1 MHz internally compensated loop. I use **58 kHz as the conservative
buck crossover**, so the outer loop is held to ≤ 5.8 kHz.

**Mode A plant.**

- On the panel's current-source side (VIN < Vmp), the buck is a constant-power load, so
  CIN = 15 µF plus the panel gives an open-loop **unstable pole of up to 1.96 kHz at VIN = 6 V**.
- Loop gain is ∂I_in/∂VOUT. It spans **0.16 to 17.8 A/V (113×)** between resistive loads near
  Voc and a 5.2 V battery at 6 V in.

**Sweep result (PI, single-diode panel fit, all reachable operating points).**

- Battery only, VIN ≥ 10 V: **68° worst phase margin at ≤ 5.8 kHz** ✓.
- Battery only, VIN ≥ 14 V: 75° ✓.
- Including 6–10 V, or mixing battery and resistive loads: **no single PI is stable everywhere**
  under the 5.8 kHz cap ✗. The low-gain points need crossover ≥ ~2.5× the unstable pole, and the
  high-gain points then cross over far above 5.8 kHz.

This is a property of the spec's plant, not of the network. The options are to limit where
Mode A may be used (question 2), or to accept a lower margin at those corners.

**Mode B and the buck's own loop.**

- At high frequency, Ci makes U2 a unity-gain follower of FB, so no AC current flows in Ri. The
  buck sees β_HF = Rb/(Rt + Rb) = 0.258, like a 3.9 V-output design.
- FB node impedance is Rt‖Rb‖Ri = 4.6 kΩ. That's low, so no Cff is needed; I'll leave a DNP
  footprint.
- Below the Mode B pole (~100 Hz), the FB reference trick raises DC loop gain by 1/(r·β_HF) ≈ 12×
  (β_DC = 1/r). The buck's loop gain is very large there, so this should only show up as a phase
  dip well below crossover. calc.py will check it: r must stay above 0 at every corner (it is
  0.27–0.36), or Mode B would latch.

## 8. Items the prompt asks to address

**Minimum on-time.** 30 V → 1.2 V needs about 40 ns, against 108 ns max. The LMR33640 keeps
tON fixed and folds back the frequency ([LMR] §8.4.3, p.17):

- frequency drops to about 370 kHz worst case
- ripple ΔI ≈ 0.94 A p-p, ΔV ≈ 16 mV

I consider this acceptable. In practice 30 V is Voc, and VIN sags under load.

**Op amp driving FB.**

- Vo > 1.0 V sources current into FB and lowers VOUT; Vo < 1.0 V sinks and raises it. Peak
  current is about 0.13 mA, against the OPA333's ±5 mA short-circuit current.
- Linear range is 0.1–3.2 V (AOL spec, [OPA] p.7).
- **Wind-up in Mode A:**
  - When VIN can't be pulled down to the target (battery full, open load, current limit),
    Vo goes to 0 and VOUT to the 5.2–5.4 V clamp.
  - **At low VBAT in Mode A the buck current-limits at 4.8–6.2 A, above the 4 A spec.** FB can
    also fall below 0.4 V, which triggers hiccup ([LMR] §7.7).
  - So firmware must use Mode A only when VBAT·4 A ≥ the panel power.
  - Recovery time from the rail is set by the PI integrator, about Ci·(Rva + Rvb)·ΔVo/ΔVIN_div;
    calc.py will put a number on it.

**INA199A2 near 0 A** ([INA] p.7). Powered from 3V3, with REF = GND (unidirectional).

- Full scale is 3.1 V / (100 × 5 mΩ) = 6.2 A.
- Offset is ±150 µV RTI, which is ±30 mA.
- Swing to GND is 5 mV typical and 50 mV max (10 k load), which is 10 mA typical and **100 mA
  worst case**.
- Gain error is ±1.5 %.
- So the firmware can resolve down to about 0.13 A worst case, or about 40 mA typical.
- True zero comes from the mechanism in §6, with VOUT setpoint < VBAT checked on the VBAT ADC,
  not from the INA reading.

**Analog switch** (TS5A3159A at 3.3 V, [SW] §6.6, p.6).

| Property | Value | Effect |
|---|---|---|
| Supply | From the 3V3 rail | VIH = 2.4 V, so MODE must swing to ≥ 2.4 V |
| Ron | ≤ 2 Ω | In series with a high-Z input, so it doesn't matter |
| Off/on leakage | ±20 nA at 25 °C, ±50 nA at 85 °C | Flows into FB; already in the table as ≤ 1.2 mV on VOUT |
| Power-off leakage | Up to 15 µA | Irrelevant, because EN is tied to 3V3 |

**Glitch on a mode change.** The integrator cap holds Vo − N, so swapping U2(+) between FB and
DAC steps Vo by (VFB − DAC):

- **A → B** raises VOUT when DAC_A > 1 V.
- Proposed firmware sequence to avoid that:
  1. Set DAC = 1.00 V and switch MODE immediately. U2(+) sees no step.
  2. Load the Mode B code that matches the present VBAT.
- **B → A** steps toward lower VOUT, which is the safe direction.
- Switch charge injection (≤ 20 pC) is negligible next to Ci.

**Back-feed when VIN < VBAT.** The battery drives VIN through the high-side FET's body diode.

- With the panel dark the load is small: a 50-cell string barely conducts at ≤ 5.2 V. The
  remaining paths are the Rva path (33 µA in Mode B), the buck's IQ of 5–34 µA, and the VIN ADC
  divider.
- **A short or reversed panel would discharge the battery through that diode with nothing to
  limit it.** I propose a series Schottky on the panel input (about 0.35 W at Imp = 1 A), plus a
  firmware rule: when VIN_ADC < VBAT + 1 V, go to Mode B with DAC = 0.

## 9. Assumptions (please correct any that are wrong)

1. **DAC:**
   - buffered, low-Z output
   - 0–3.3 V
   - offset ±2 mV, gain error ±0.25 % including its reference
   - no per-board calibration

   This drives requirement 6c at low VIN.
2. The MODE GPIO's VOH ≥ 2.4 V, and the 3V3 rail is 3.0–3.6 V.
3. Logic-level NMOS for QA, QB and QI, with Vth(max) ≤ 1.5 V and **off-leakage ≤ 100 nA at
   VDS ≤ 7 V.** Datasheets usually specify IDSS only at the rated VDS, so this needs a part with
   a usable spec.
4. Buck crossover is 58 kHz, from datasheet eq. 9 (see §7).
5. Panel: single-diode fit to Voc 30 V, Vmp 24 V, Imp 1 A, which gives Isc 1.107 A and
   n·Ns·Vt = 2.57 V. Battery: an ideal source behind 50 mΩ. No battery: 1.3 Ω to open.
6. EN comes from the +3V3 rail through a divider (about 3.0 V at EN). The buck can't run without
   the MCU rail, and input UVLO is the internal 3.8 V. PG is not used.
7. The PFM light-load VOUT rise is unspecified in the datasheet. It's covered by the margin in
   requirement 3 and left out of 6a.

## 10. Candidate parts (to import in step 3, after your OK)

| Part | LCSC | JLC tier |
|---|---|---|
| LMR33640DDDAR | C1852154 | ext |
| INA199A2DCKR | C131913 | ext |
| OPA333AIDBVR | C30878 | ext |
| TS5A3159ADBVR | C128405 | ext |

Still to pick:

- a logic-level NMOS ×3, basic part if one meets assumption 3
- 0.1 % 0603 thin-film resistors ×8, extended
- 1 % basics for the pull-ups/pull-downs and EN divider
- caps: COUT for 20 µF effective at 5.4 V and CIN for 15 µF effective at 30 V, sized from the
  vendor DC-bias curves; plus CHF 220 nF/50 V, CBOOT 100 nF, CVCC 1 µF/16 V
- 3.3 µH inductor rated ≥ 6.2 A saturation
- 5 mΩ shunt
- input Schottky, if wanted
- MCU connector
