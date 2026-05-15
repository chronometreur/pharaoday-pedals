# Power Supply Standard — pharaoday-pedals

Applies to every pedal in this repo from `fuzz-pareidolia/v1.0` onward.
The `booster` will adopt this standard on its next major version bump.

---

## Rationale

Guitar pedal power supplies are noisy. A cheap daisy-chained supply can inject
60/120 Hz hum, switching noise, and ground loops into the signal chain. These
problems are preventable at the circuit level with three inexpensive components.
This standard makes that protection mandatory and consistent across all builds.

---

## Required components

Every pedal must include the following three elements in its power section,
between the DC jack and the rest of the circuit:

### 1. Reverse polarity protection — 1N5817 (or 1N5819)

A Schottky diode in series with the positive supply rail.

```
DC jack (+) ──►|── VCC rail
               1N5817
```

**Why Schottky:** Low forward voltage drop (~0.2–0.3V vs ~0.6V for 1N400x),
so the pedal still operates correctly at 9V. Protects against accidental
center-positive supplies without wasting headroom.

**Acceptable substitutes:** 1N5819, BAT46. Do NOT use 1N4001/4007 — the 0.6V
drop is unacceptable at 9V.

### 2. Bulk filter capacitor — 100µF electrolytic, 16V or 25V minimum

In parallel between VCC (after the diode) and GND.

```
VCC ──┬──
      +
    100µF
      -
GND ──┴──
```

**Purpose:** Absorbs low-frequency supply noise (hum from transformers, ripple
from unregulated supplies). The 100µF value is a minimum; larger values (220µF,
470µF) are acceptable and can be used if board space allows.

**Polarity:** Observe polarity — positive terminal to VCC.

### 3. High-frequency bypass capacitor — 100nF film or ceramic, 50V minimum

In parallel with the bulk capacitor, physically close to the circuit's VCC pin.

```
VCC ──┬──
    100nF
GND ──┴──
```

**Purpose:** The electrolytic is ineffective above a few kHz due to its own
inductance. The 100nF cap handles high-frequency switching noise that the
electrolytic misses. Film (polyester/polypropylene) is preferred; X7R ceramic
is acceptable.

---

## Reference schematic section

```
                1N5817
DC jack (+) ──►|────────┬──── VCC (to circuit)
                        │
                      100µF   100nF
                        │       │
DC jack (−) ────────────┴───────┴──── GND
```

---

## Component values — quick reference

| Component | Value | Rating | Notes |
|---|---|---|---|
| D1 (protection) | 1N5817 | 20V / 1A | Schottky, series on V+ |
| C1 (bulk filter) | 100µF | 16V min | Electrolytic, parallel to rails |
| C2 (HF bypass) | 100nF | 50V min | Film or ceramic, parallel to rails |

---

## What this standard does NOT cover

- **Voltage regulation:** This standard does not impose a regulator (78L09,
  LM317, etc.). If a specific pedal requires regulated voltage, that is a
  pedal-level design decision documented in that pedal's own README.
- **Grounding and shielding:** Star grounding, chassis grounding, and shielded
  cable are build-level concerns outside the scope of this document.
- **Isolated supplies:** If using an isolated supply (Cioks, Strymon Zuma, etc.),
  these components still add value as local decoupling and protection.

---

## Adoption in existing pedals

| Pedal | Status |
|---|---|
| `booster` | Partially adopted (1N5817 + 100µF present); 100nF bypass cap to be added on next version bump |
| `fuzz-pareidolia` | Full standard from v1.0 |
