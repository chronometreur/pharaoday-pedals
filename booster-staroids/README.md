# Pharaoday Booster Staroids

A simple single-transistor guitar booster based on classic LPB-1 style circuits.

This version focuses on:
- simplicity
- learnability
- reproducibility

---

## 🎯 Overview

This is a minimal analog booster using a single NPN transistor stage.

It amplifies the guitar signal to:
- push an amplifier harder
- increase sustain
- add harmonic character

---

## ⚙️ Features

- Single transistor gain stage
- True bypass (3PDT switch)
- Output level control
- Reverse polarity protection (Schottky diode)
- Power filtering (electrolytic capacitor)

---

## 🔬 Circuit Description

The circuit consists of:

- Input coupling capacitor
- Bias network (voltage divider)
- Common-emitter transistor amplifier
- Output coupling capacitor
- Volume control

---

## 📊 Expected Behavior

- Moderate gain boost
- Slight coloration depending on transistor
- Clean at low input levels
- Gradual saturation at higher input levels

---

## 📦 Build Contents

- Schematic
- BOM (Bill of Materials)
- Wiring diagram (optional)
- Enclosure layout (optional)

---

## 🔁 Versioning

### v1.0
- Basic booster circuit
- Baseline for learning and iteration

---

## ⚠️ Notes

- This version may exhibit some noise depending on layout and power supply
- Later versions will include improved filtering and layout refinements

---

## 📚 Related Documentation

See `/docs` for general guidelines:

- Simulation → `/docs/simulation.md`
- Layout → `/docs/layout.md`
- Debugging → `/docs/debugging.md`

---

## 📄 License

MIT License
