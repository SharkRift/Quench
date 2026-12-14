# Quench

**Superconducting speed controller for FPV motors.**

Quench replaces the electronic speed controller (ESC) — not the motor. The motor stays
an ordinary off-the-shelf unit (e.g. T-Motor F40 Pro IV). What changes is the device
that drives it: MOSFET switching is replaced by superconducting thin-film switches that
are triggered into the normal state ("quench") and cooled back into superconductivity.

> **This is not a superconducting motor, and not an "ESC with superconductors inside".
> It is a speed controller built on a different physical principle.**

A SharkRift research project. Open source under BSD-3-Clause. SharkRift is for-profit;
the research is published.

---

## System architecture

The switch package lives on the **fixed side of the airframe**, not on the rotor:

```
battery + flight controller
        |
        v
+---------------------- supercond. speed controller (fixed) ---------------------+
|  Quench switches x12 (on Rime 77 K cold head)  |  optical trigger  |  Rime      |
|                   三相 line out                                                  |
+--------------------------------------------------------------------------------+
        |
        v
   ordinary motor (rotor spins)
```

**Hard constraint:** no fiber may attach to a rotating part — it would twist and snap
within a few revolutions. Switches, laser, and cryocooler are one fixed module; three
phase wires run to the motor.

The controller module is what gets built. The motor is bought.

---

## Why a speed controller, not a motor

Earlier framing was "replace the motor's copper windings with superconductor". That
puts superconductor exactly where it performs worst: the stator carries high-frequency
AC, and AC magnetic hysteresis loss destroys the DC-zero-resistance advantage.

A BLDC is "DC" only at the supply. Its windings carry three-phase AC: at 30,000 rpm with
7 pole pairs the electrical frequency is 4,144 Hz (83× household mains), with 24,864
commutation events per second. Hysteresis loss scales with frequency.

Moving the superconducting element into the **controller** removes it from the AC
armature and turns the problem into a switching problem — which is what Quench is.

---

## The switching problem

A superconducting switch is a real device. Published work: BNL demonstrated RF-induced
quench with 5 ms switching; laser-driven NMR persistent-current switches operate in the
millisecond range. The difficulty is asymmetry:

- **Open (superconducting → normal):** laser can inject energy in nanoseconds.
- **Close (normal → superconducting):** heat must be removed; rate is set by cooling.

For a full F40-speed controller the duty is brutal: 8,288 quench events per phase per
second, 12 switches, ~99,456 total events/s, each phase period 0.12 ms.

### Why laser, and not something cheaper

Five ways to force a quench — push temperature, magnetic field, or current past
critical:

| Method | Speed | Problem |
|---|---|---|
| Resistive heater / heat pulse | ms–s | Too slow; NMR-style |
| Magnetic field (magneto-controlled) | Slow | Low inverter frequency; **false-triggered by external fields** |
| Over-current (I > Ic) | — | Unstable joint heating |
| RF inductive coil | 5 ms (BNL) | **83× slower than our 0.06 ms half-period** |
| **Optical (laser)** | **ns pulse** | **High frequency, immune to EMI, reliable** |

The four permanent-magnet motors on the airframe generate strong, changing magnetic
fields. A magneto-controlled switch would false-trigger in flight. Laser light travels
in fiber and cannot be disturbed by those fields. The expensive laser buys immunity,
not just speed. (See CN107453631A for the optical-vs-magneto comparison.)

---

## Switch design

Baseline DUT (see `ALPHA_ZERO_SPEC.md` in the project notes):

| Item | Value |
|---|---|
| Substrate | 10×10 mm sapphire |
| Superconducting layer | REBCO, 3 µm |
| Tc | ≥90 K (measured, not assumed) |
| Bridge (v1) | 2 mm × 0.5 mm |
| Bridge volume | 3×10⁻¹² m³ |
| Bridge mass | 1.89×10⁻⁸ kg |
| Heat capacity | 5.67×10⁻⁶ J/K |
| Energy to quench (15 K rise) | 0.085 mJ |
| Normal-state resistance | 1.33 Ω (ρL/A) |
| R_normal / R_superconducting | >1.3×10⁶ |

**The core trade-off:** shrink the bridge → less energy to quench (good), but also less
current capacity (bad). Bridge area, current capacity, trigger energy, cost, and speed
are all tied to the same variable. Move one, the whole chain moves.

### The "no Q-switching" route (selected for Zero-1)

A 905 nm pulsed laser diode — the sort used in rangefinders — produces a pulse from a
pure electrical drive, with **no Q-switching and no optical cavity**. ¥1,300, 0.0375 mJ
per pulse. Combined with a bridge shrunk 2.27× (to 0.44 mm²), the energy is sufficient
and current capacity remains **108 A** — 2.6× the F40 peak of 42 A. This is the first
variant where "cut trigger energy" and "keep enough current" both hold.

Total for 12 independent sources would be ¥15,600 — see Quench-Optics for the routed
single-source architecture that replaces this.

---

## Product naming

Development stages: **Alpha Zero → Alpha X → Beta Zero → Beta X → Zero RC →
Zero release prototype → Q1**. Q1 is the first product, not the prototype.

Six series — **Q / U / E / N / C / H** — each targets a different audience, and together
spell the parent brand QUENCH. Audience definitions are intentionally left open until
there is a real product to define them.

---

## Milestones

- **Zero-1:** make a motor turn. 600 rpm class is fine; slow recovery is fine.
  Requires Rime-01 at 77 K / ≥100 mW. At 600 rpm the cooling load is only 83 mW —
  50× less than F40 speed. This is the only active milestone.
- **Alpha Zero:** one film, repeated quench–recover cycles, verified on an oscilloscope.
  See the acceptance spec (8 numbered criteria: superconducting state, measurable normal
  resistance, laser triggers quench, cooling resets, 100-cycle survival, no self-latching
  from sense current, spot position, complete raw data).
- **Beta and beyond:** 12 switches, optical routing, higher speed. Not started.

Everything downstream waits on Rime-01.

---

## Safety

- 1064 nm is invisible; it can permanently damage retina without pain or blink reflex.
  OD4+ eyewear, enclosed beam path, trained adult present. Non-negotiable.
- 905 nm pulsed diodes are also hazardous to eyes; treat with the same discipline.
- Cryogenic and high-pressure work belongs to Rime's safety section.

---

## License

BSD-3-Clause. © SharkRift.
