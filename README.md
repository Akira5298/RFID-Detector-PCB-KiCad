# RFID Detector PCB Design — KiCad

A mixed-signal RFID detector PCB design project integrating analogue signal-conditioning circuitry, an ATtiny25 microcontroller, a 16×2 LCD, and an SMT buzzer on a two-layer PCB. The project covers schematic capture, custom component libraries, printed spiral antenna layout, PCB routing, and automated electrical and design rule checks using GitHub Actions.

> **Project status: fully routed; final design verification in progress.** The latest verified KiCad 10.0.8 checks report zero unconnected items, zero DRC errors, one DRC warning, zero ERC errors, and ten ERC warnings. The antenna and circuit have not been physically validated, and the board is not yet fabrication-ready.

## Circuit schematic

![RFID detector circuit schematic](images/schematic-overview.webp)

The schematic comprises the RFID detection network, rectification and filtering, analogue signal conditioning, virtual-ground reference, battery supply, ATtiny25 microcontroller, LCD interface, programming header, buzzer, and reset switch.

## Design features

- **Mixed-signal circuit integration:** analogue detection and signal-conditioning stages combined with microcontroller-based digital interfaces.
- **Two-layer PCB design:** component placement, front- and back-layer copper routing, vias, and power and ground copper zones.
- **Printed spiral antenna:** custom PCB spiral inductor footprint (L1), with both terminals routed to the detection circuit. Antenna performance remains unvalidated.
- **Power distribution:** routed battery and switch connections, with GND stitching vias and copper bridges to restore ground-plane continuity.
- **Custom component libraries:** project-specific symbols and footprints for the LCD, buzzer, spiral inductor, switches, and connector.
- **Design-rule refinement:** resolved switch-hole clearance violations, silkscreen overlaps, disconnected copper regions, a redundant VCC via, and resistor and capacitor footprint-library mismatches.
- **Automated verification:** headless ERC, DRC, copper-zone refill, schematic–PCB parity checks, and downloadable diagnostic reports through GitHub Actions.

## Verification status

Latest verified results: **4 December 2026 · KiCad 10.0.8**.

| Check | Result |
|---|---:|
| Unconnected items after copper-zone refill | 0 |
| PCB DRC errors | 0 |
| PCB DRC warnings | 1 |
| Schematic ERC errors | 0 |
| Schematic ERC warnings | 10 |
| Reported schematic–PCB parity issues | 0 |

The remaining DRC warning concerns the U1 SOIC-8 footprint-library mismatch. The outstanding ERC warnings concern wire endpoints, off-grid connections, and symbol-library mismatches. Results apply to the enabled checks; ignored rules still require review.

The post-refill DRC report is the reference for connectivity because power and ground connections depend on filled copper zones. The pre-refill report is retained for diagnostic comparison.

## Custom component libraries

| Component | Symbol library | Footprint library |
|---|---|---|
| 16×2 LCD | `Symbols/Opto.kicad_sym` | `Footprints/Opto.pretty/` |
| SMT buzzer | `Symbols/Speaker.kicad_sym` | `Footprints/Speaker.pretty/` |
| Printed spiral inductor | `Symbols/Passives.kicad_sym` | `Footprints/Passives.pretty/COIL.kicad_mod` |
| Switches and connector | `Symbols/X7.kicad_sym` | `Footprints/X7.pretty/` |

<table>
<tr>
<td align="center"><img src="images/buzzer-symbol.webp" width="300" alt="SMT buzzer schematic symbol" /></td>
<td align="center"><img src="images/buzzer-footprint.webp" width="300" alt="SMT buzzer PCB footprint" /></td>
</tr>
<tr><td align="center"><em>Buzzer symbol</em></td><td align="center"><em>Buzzer footprint</em></td></tr>
<tr>
<td align="center"><img src="images/lcd-symbol.webp" width="300" alt="LCD schematic symbol" /></td>
<td align="center"><img src="images/lcd-footprint.webp" width="300" alt="LCD PCB footprint" /></td>
</tr>
<tr><td align="center"><em>LCD symbol</em></td><td align="center"><em>LCD footprint</em></td></tr>
</table>

## Repository structure

```text
.
├── README.md
├── .gitignore
├── rfid.kicad_pro             # KiCad project settings
├── rfid.kicad_sch             # Circuit schematic
├── rfid.kicad_pcb             # Routed two-layer PCB
├── fp-lib-table               # Project footprint libraries
├── sym-lib-table              # Project symbol libraries
├── Symbols/                   # Four custom symbol libraries
├── Footprints/
│   ├── Opto.pretty/
│   ├── Speaker.pretty/
│   ├── X7.pretty/
│   └── Passives.pretty/       # Printed spiral antenna footprint
├── images/                    # Schematic and component screenshots
├── docs/
│   └── DESIGN-STATUS.md       # Engineering checklist
└── .github/workflows/
    └── kicad-checks.yml       # Automated ERC and DRC workflow
```

## Opening the project

Open `rfid.kicad_pro` in KiCad 10, keeping the repository's directory structure intact. The project library tables use `${KIPRJMOD}` to resolve the custom libraries. Refill copper zones in the PCB Editor before running DRC.

## Automated design checks

The project can also be checked without a local KiCad installation:

1. Open the repository on GitHub.
2. Navigate to **Actions → KiCad Design Checks → Run workflow**.
3. Download the `kicad-design-reports` artifact from the completed run.
4. Review `erc.txt`, `drc.txt`, and `status.txt`.

The workflow installs KiCad and its standard libraries, runs ERC and DRC with schematic parity, and captures copper-fill diagnostics. Reports are uploaded even when violations cause the workflow to fail. These checks verify design-rule compliance, not physical RFID detection performance.

## Remaining engineering work

- Resolve the outstanding footprint and schematic warnings and review ignored checks.
- Verify component datasheets, pin mappings, footprints, mechanical clearances, and power requirements.
- Validate the printed antenna's inductance, resistance, resonance, RF sensitivity, copper keepouts, and interaction with nearby traces and ground planes.
- Prepare and inspect Gerber, drill, and bill-of-materials files before fabrication.
- Develop or validate firmware and test an assembled prototype before claiming functional RFID detection.

The spiral antenna is an exploratory replacement footprint, not a laboratory-validated antenna. No physical prototype, validated firmware, or measured RFID detection performance is included. See [Design status](docs/DESIGN-STATUS.md) for the engineering checklist; the verification figures above supersede earlier draft-stage results.

## Origin and attribution

This project originated from a PCB layout teaching exercise using starter circuit and component-library materials. It documents the resulting student KiCad design and subsequent layout, routing, library, and automated verification improvements. It is not presented as an independently developed or manufacturing-verified RFID product. The original laboratory handout is not redistributed. Public redistribution of course or third-party materials remains subject to their applicable permissions and licensing terms.
