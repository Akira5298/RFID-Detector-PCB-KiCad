# RFID Detector PCB Design — KiCad

Mixed-signal RFID detector **PCB design exercise** developed using KiCad, bringing together analogue detection circuitry, an ATtiny25 microcontroller, a 16×2 LCD interface and a buzzer on a two-layer circuit board.

> **Project status — design draft, not fabrication-ready.** The PCB layout includes a *proposed, unvalidated* spiral antenna footprint. The antenna/battery connections have not all been routed, ERC/DRC results are not yet available, and no validated firmware, physical test or working RFID detection result is included. See [Design status](docs/DESIGN-STATUS.md).

## Circuit schematic

![RFID detector circuit schematic](images/schematic-overview.webp)

The schematic includes labelled functional blocks for the RFID detection network, analogue decoupling, virtual-ground reference, power supply, ATtiny25 microcontroller, 16×2 LCD, programming header, buzzer and reset switch.

## Features and design work

- **Mixed-signal schematic design:** RFID detector input, rectifier/filter and analogue signal-conditioning stages alongside microcontroller-based digital interfaces.
- **Board-level integration:** battery supply, switches, six-pin programming connector, LCD and surface-mount buzzer.
- **Custom KiCad libraries:** symbols and footprints for components not covered by the original library setup, including LCD and buzzer.
- **Two-layer PCB layout:** component placement, existing copper tracks and copper zones, plus a *provisional* PCB spiral antenna (`L1`) added to the latest draft.
- **Verification preparation:** GitHub Actions workflow for KiCad electrical rule checking (ERC) and design rule checking (DRC), runnable without installing KiCad locally.

## Custom component libraries

| Component | Symbol library | Footprint library |
|---|---|---|
| 16×2 LCD | `Symbols/Opto.kicad_sym` | `Footprints/Opto.pretty/` |
| SMT buzzer | `Symbols/Speaker.kicad_sym` | `Footprints/Speaker.pretty/` |
| Printed spiral inductor (prototype) | `Symbols/Passives.kicad_sym` | `Footprints/Passives.pretty/COIL.kicad_mod` |
| Switches and connector | `Symbols/X7.kicad_sym` | `Footprints/X7.pretty/` |

<table>
<tr>
<td align="center"><img src="images/buzzer-symbol.webp" width="300" alt="SMT buzzer schematic symbol" /></td>
<td align="center"><img src="images/buzzer-footprint.webp" width="300" alt="SMT buzzer PCB footprint" /></td>
</tr>
<tr><td align="center"><em>Buzzer symbol</em></td><td align="center"><em>Buzzer footprint</em></td></tr>
<tr>
<td align="center"><img src="images/lcd-symbol.webp" width="300" alt="LCD schematic symbol" /></td>
<td align="center"><img src="images/lcd-footprint.webp" width="300" alt="LCD footprint" /></td>
</tr>
<tr><td align="center"><em>LCD symbol</em></td><td align="center"><em>LCD footprint</em></td></tr>
</table>

## Repository structure

```text
.
├── README.md
├── .gitignore
├── rfid.kicad_pro             # KiCad project
├── rfid.kicad_sch             # Circuit schematic
├── rfid.kicad_pcb             # Provisional PCB placement/routing
├── fp-lib-table               # Local footprint paths
├── sym-lib-table              # Local symbol paths
├── Symbols/                   # Four custom symbol libraries
├── Footprints/                # Library-specific .pretty folders
│   ├── Opto.pretty/
│   ├── Speaker.pretty/
│   ├── X7.pretty/
│   └── Passives.pretty/      # Includes provisional COIL
├── images/                    # Screenshots of schematic and custom components
├── docs/
│   └── DESIGN-STATUS.md       # Outstanding engineering checks
└── .github/workflows/
    └── kicad-checks.yml       # On-demand headless ERC/DRC
```

## Opening or checking the design

Open `rfid.kicad_pro` using KiCad, with all folders retained in their existing relative locations. The project library tables refer to `${KIPRJMOD}` and should resolve when opened from the repository root.

**No KiCad installed locally?** Once this repository is pushed to GitHub, open **Actions → KiCad Design Checks → Run workflow**. GitHub will install KiCad in a temporary runner, run ERC and DRC, and upload reports. The checks may **fail** until the outstanding routes, library issues, and design-rule violations are resolved — a failed check is useful diagnostic evidence, not an indication that the PCB has already been validated.

## Design status and limitations

The provided spiral antenna is a **newly generated trial footprint**, not the antenna originally implemented or electrically verified during the laboratory. Its resonance, inductance, sensitivity, fit, manufacture constraints, track clearance, and current return route require checking. Some connections were displaced by relocating the battery. The design is therefore suitable as a documented **EDA work-in-progress** but should not be sent for fabrication in its current state.

See [DESIGN-STATUS.md](docs/DESIGN-STATUS.md) for specific remaining actions.

## Origin and attribution

This work originated from a PCB layout teaching exercise with **starter circuit and component-library materials**. The repository documents the resulting student KiCad design and subsequent exploratory modifications, not an independently developed, manufacturing-verified RFID product. The original laboratory handout is not redistributed here. If source materials are subject to course or third-party licensing restrictions, confirm public redistribution permission before making the repository public.
