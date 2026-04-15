# pharaoday-pedals

A documented journey into DIY guitar effects pedals — schematics, SPICE simulations,
bill of materials, build notes, and photos. Each pedal is explored iteratively: starting
from a reference circuit, then refined through simulation, listening tests, and physical
construction.

Circuits are classic topologies that have existed for decades. Nothing here is an original
invention — the value is in the documentation, the decisions made along the way, and the
hands that built it in Mexico City.

---

## What is pharaoday?

**pharaoday** is the handle under which these builds are documented. It is not a brand —
it is a name that marks authorship of the documentation, photographs, and notes, not of
the underlying circuit designs.

---

## Repository structure

Each pedal gets its own subdirectory at the root level:

```
pharaoday-pedals/
├── README.md               ← you are here
├── _resources/             ← shared assets (KiCad libraries, supplier notes, tools)
│   ├── suppliers.md
│   └── kicad-libs/
├── booster/                ← one folder per pedal
│   ├── README.md
│   ├── schematic/
│   ├── spice/
│   ├── bom/
│   ├── build-notes.md
│   └── media/
├── fuzz/
│   └── ...
└── overdrive/
    └── ...
```

### Pedal subdirectory conventions

| Path | Contents |
|---|---|
| `README.md` | Circuit overview, design decisions, version history, what was learned |
| `schematic/` | KiCad project or exported PDF; one file per major version |
| `spice/` | LTspice `.asc` simulation files and exported plots |
| `bom/` | Bill of materials as `.csv` or Markdown table, with supplier and part number |
| `build-notes.md` | Chronological log: what was built, what failed, what was fixed |
| `media/` | Photos of protoboard, PCB, enclosure, and finished pedal |

---

## Versioning

Tags follow the pattern `<pedal>/<semver>`, for example `booster/v2.0`.

Version numbers signal the nature of the change:

| Change | Version bump |
|---|---|
| Component value tweak, layout improvement | `v1.x → v1.x+1` |
| New feature that changes what the pedal does | `vX.0 → vX+1.0` |
| Complete redesign or different topology | `v1.x → v2.0` |

### Examples

| Tag | Description |
|---|---|
| `booster/v1.0` | Initial reference circuit |
| `booster/v1.1` | Component adjustments after simulation |
| `booster/v2.0` | Added clean/hot toggle |
| `booster/v3.0` | Added treble and bass controls |

Commit messages explain *why* a change was made, not just what changed:

```
booster v1.1: lower R3 from 100k to 68k to reduce high-freq peak

Simulation showed an unwanted resonance around 8kHz with the original value.
68k was chosen after A/B listening on protoboard. See spice/freq_response_v1.1.png.
```

---

## Build process

Each pedal generally follows this sequence, reflected in the git history:

1. **Reference** — identify a canonical circuit and document the source
2. **Simulation** — run SPICE to understand frequency response and gain
3. **Refinement** — improve based on simulation findings
4. **Protoboard** — build on breadboard, measure, listen
5. **BOM finalization** — confirm component values and sources
6. **Enclosure** — drill, paint, wire, and photograph the final build

Not every pedal reaches step 6. That is fine — the documentation is the artifact.

---

## Tools

- **Schematic / PCB:** [KiCad](https://www.kicad.org/) (open source)
- **Simulation:** [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) (free)
- **Construction:** protoboard first, then stripboard or custom PCB

---

## 📚 Documentation

- [Simulation Guidelines](_docs/simulation.md)
- [Layout Guidelines](_docs/enclosure_layout.md)
- [Debugging Guide](_docs/debugging.md)

---

## License

Documentation, schematics, simulations, and notes in this repository are released under
[Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

You are free to use, adapt, and share this work as long as you give credit and distribute
derivatives under the same license.

The underlying circuit topologies are classic designs in the public domain and are not
claimed as original work.
