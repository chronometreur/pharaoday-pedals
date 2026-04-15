# SPICE Simulation Guidelines for Guitar Pedals

This document defines recommended practices for simulating guitar pedal circuits in SPICE (LTspice or similar tools).

The goal is not to perfectly replicate real-world tone, but to:
- understand circuit behavior
- analyze gain and bias
- evaluate frequency response
- observe clipping and headroom

---

## 🎸 Guitar Signal Characteristics

A real guitar signal is:
- not a pure sine wave
- dynamic in amplitude
- dependent on pickups and playing style

Typical ranges:

| Pickup Type | Peak Voltage |
|------------|-------------|
| Single coil | 10mV – 100mV |
| P90 | 50mV – 150mV |
| Humbucker | 100mV – 300mV |

---

## 🔊 Recommended Input Signals

### 1. Small Signal (Linear Analysis)

Used to observe:
- biasing
- linear gain
- frequency response

```spice
SINE(0 10m 1k)
```

### 2. Typical Guitar Signal

Used to approximate real playing conditions:

```spice
SINE(0 50m 440)
```

or

```spice
SINE(0 100m 1k)
```

### 3. High Signal (Clipping / Headroom)

Used to analyze:
- saturation
- distortion behavior
- dynamic compression

```spice
SINE(0 250m 1k)
```

## 📊 Recommended Test Set

For consistent analysis, test circuits with:

```spice
SINE(0 10m 1k)
SINE(0 50m 440)
SINE(0 100m 1k)
SINE(0 250m 1k)
```

## 🎚️ Frequency Selection

### Standard Test Frequency
- 1 kHz → ideal for general analysis

### Guitar-Relevant Frequencies
| Note | Frequency |
|------|-----------|
| Low E (E2) | 82.4 Hz |
| A2 | 110 Hz |
| D3 | 146.8 Hz |
| A4 | 440 Hz |
| Mid reference | 1 kHz |
| High content | 2–5 kHz |

## 📊 What to Look For in Simulation

### 1. DC Operating Point (Bias)

Run:
.op

Check:
- Base voltage ≈ 0.6–0.7V above emitter
- Collector voltage ≈ 30–70% of supply (ideal ~4–6V on 9V)

Good sign:
- Transistor is in active region

Bad signs:
- Collector ≈ 0V → saturated
- Collector ≈ 9V → cutoff

### 2. Gain (Amplitude)

Run transient:
.tran

Compare:
- Input vs Output amplitude

Good:
- Output clearly larger than input

Too low:
- weak amplification

Too high:
- risk of clipping

### 3. Clipping Behavior

Increase amplitude (100m → 250m)

Look for:
- waveform flattening

Good:
- smooth, asymmetrical clipping

Bad:
- hard clipping too early
- waveform collapses

### 4. Frequency Response

Run:
.ac dec 200 10 100k

Look for:
- flat response in guitar range (80Hz–5kHz)

Good:
- no severe low-end loss
- smooth roll-off

Bad:
- early bass cut (thin sound)
- harsh peaks

### 5. Noise Susceptibility (Indirect)

Check:
- stability of waveform
- absence of oscillations

Bad:
- high-frequency ringing
- unstable output

## 🎯 What Defines a “Good” Circuit

A functional booster should:

- Bias correctly (active region)
- Amplify signal cleanly at low input
- Begin clipping gradually at higher input
- Preserve most of guitar frequency range
- Remain stable (no oscillation)

## ⚠️ Important Notes And Limitations

- SPICE simulations do NOT fully represent real tone
- transistor variation is not captured unless modeled explicitly
- component tolerances are not automatically included
- real pickups have complex impedance, not just voltage sources

Also SPICE does NOT model:
- real pickup impedance perfectly
- component tolerances
- transistor variability
- human perception of tone

## 🔧 Optional Improvements

For more realistic simulations:

- add input impedance model for pickups
- use multiple sine sources (harmonics)
- import recorded waveforms (advanced)

## 🎯 Conclusion

Use SPICE as a behavioral tool, not a tone oracle.

Focus on:

- understanding how the circuit works
- comparing design changes
- validating assumptions before building

## 📌 Related

Each pedal directory may include:

- its own simulation files
- specific test conditions
- parameter variations
