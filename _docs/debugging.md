# Debugging Guide for DIY Guitar Pedals

This document provides a practical, step-by-step approach to diagnosing and fixing issues in DIY guitar pedals.

---

## 🎯 Goal

Quickly identify and fix problems such as:
- No sound
- Weak signal
- Excessive noise
- Intermittent behavior

---

## 🧰 Required Tools

- Multimeter (voltage + continuity)
- Audio probe (optional but highly recommended)
- Soldering iron (for rework)
- Known-good cables, guitar, and amp

---

## 🔌 Step 0: External Checks (Always First)

Before opening the pedal:

- Check cables
- Check guitar and amp
- Try another power supply (9V center negative)
- Verify pedal works in bypass

---

## ⚡ Step 1: Power Verification

With power connected:

- Measure voltage at DC jack → ~9V
- Measure after protection diode → ~8.7–9V
- Measure V+ on circuit

### Common issues
- Reverse polarity diode installed backwards
- Bad DC jack wiring
- Ground not connected

---

## 🔍 Step 2: Visual Inspection

Look for:

- Cold solder joints
- Solder bridges
- Wrong component values
- Incorrect transistor orientation
- Electrolytic capacitor polarity

---

## 📏 Step 3: Continuity Check

With power OFF:

- Check ground continuity across circuit
- Verify connections match schematic
- Ensure no unintended shorts

---

## 🎧 Step 4: Audio Probe (Signal Tracing)

Use an audio probe to follow signal path:

1. Input jack
2. After input capacitor
3. Transistor base
4. Transistor collector
5. Output capacitor
6. Output jack

### Interpretation

| Point | Expected |
|------|---------|
| Input | Clean signal |
| Base | Slightly attenuated |
| Collector | Amplified signal |
| Output | Same as collector (AC coupled) |

---

## 🔬 Step 5: DC Bias Check

Measure:

- Base voltage ≈ 0.6–0.7V above emitter
- Collector voltage ≈ 4–6V (for 9V supply)

### Problems

| Symptom | Likely Cause |
|--------|-------------|
| Collector ≈ 0V | Saturation (wrong resistor / short) |
| Collector ≈ 9V | Cutoff (no bias / bad transistor) |

---

## 🔊 Step 6: Noise Issues

### Common causes

- Long input wires
- Poor grounding
- Power wires near signal wires
- Missing decoupling capacitor (100nF)

### Fixes

- Shorten wires
- Use star ground
- Twist power wires
- Add/verify decoupling capacitor

---

## 🔁 Step 7: Switch Issues

Symptoms:
- No effect when engaged
- Signal cuts in/out

Check:
- 3PDT wiring
- continuity between lugs
- LED switching wiring

---

## 🔥 Step 8: Common Failure Cases

### No sound at all
- No power
- Bad ground
- wrong jack wiring

### Bypass works, effect doesn’t
- transistor dead or miswired
- wrong resistor values
- missing connection

### Very low volume
- wrong bias
- bad transistor gain
- wrong capacitor value

### Loud hum
- grounding issue
- poor layout

---

## 🧠 Debugging Philosophy

- Change ONE thing at a time
- Measure, don’t guess
- Start from power → input → output
- Trust the schematic, verify the build

---

## 🎯 Conclusion

Most pedal issues are:
- wiring mistakes
- soldering issues
- grounding problems

A systematic approach will solve almost all of them.
