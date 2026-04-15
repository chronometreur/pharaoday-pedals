# Layout Guidelines for Guitar Pedals (1590B Enclosure)

This document defines best practices for physical layout and wiring inside a guitar pedal enclosure.

Good layout is critical for:
- reducing noise and hum
- ensuring mechanical reliability
- improving serviceability
- achieving a professional build quality

---

## 🧠 Core Principles

### 1. Keep Signal Paths Short
- Shorter wires = less noise pickup
- Especially important for:
  - input signal (high impedance)
  - connections around the transistor

---

### 2. Separate Power and Audio

- Route **power lines (9V, GND)** away from signal lines
- Avoid running them in parallel for long distances

---

### 3. Use a Star Ground

- Connect all grounds to a **single point**
- Avoid ground loops

Example:
- jack sleeves
- PCB ground
- DC jack ground

All meet at one node

---

### 4. Twist Power Wires

- Twist +9V and GND together
- Reduces electromagnetic noise

---

## 📦 Component Placement (1590B)

Typical layout:

Top (front of pedal):
- Potentiometer
- LED

Middle:
- PCB

Bottom:
- Footswitch

Sides:
- Input (right)
- Output (left)

---

## 🔧 Practical Layout Strategy

### Input Side (High Impedance)

- Keep wiring short
- Avoid crossing with power wires
- Use shielded wire if needed

---

### Output Side

- Less sensitive than input
- Still keep wiring clean

---

### Power Section

- Place near DC jack
- Keep filtering capacitors close

---

## ⚡ Noise Reduction Tips

- Keep wires short and direct
- Avoid loops in wiring
- Use consistent color coding:
  - red = +9V
  - black = GND
  - yellow = input
  - green = output

---

## 🔩 Mechanical Stability

- All external components must be:
  - panel-mounted
  - secured with nuts

Includes:
- jacks
- potentiometer
- footswitch
- LED bezel

---

## 🔥 Common Mistakes

- long input wires
- poor grounding
- crossing power and signal wires
- loose components

---

## 🎯 Conclusion

A clean layout:
- reduces noise
- improves reliability
- makes your pedal easier to debug

Treat layout as part of the design, not an afterthought.
