# RFID Detector PCB Design — KiCad

A mixed-signal RFID detector PCB design project integrating analogue signal-conditioning circuitry, an ATtiny25 microcontroller, a 16×2 LCD, and an SMT buzzer on a two-layer PCB. The project covers schematic capture, custom component libraries, printed spiral antenna layout, PCB routing, and automated electrical and design rule checks using GitHub Actions.

> **Project status: fully routed; ERC and post-refill DRC verified.** The final rule-checking run on KiCad 10.0.8 reported zero errors, zero warnings, zero unconnected items and no ignored checks. The antenna, component suitability and physical performance have not been validated; this is not a fabrication-ready release.

## Circuit schematic

![RFID detector circuit schematic](images/schematic-overview.webp)

The image above is an earlier design illustration; the current schematic is `rfid.kicad_sch`.

The schematic comprises the RFID detection network, rectification and filtering, analogue signal conditioning, virtual-ground reference, battery supply, ATtiny25 microcontroller, LCD interface, programming header, buzzer, and reset switch.

## Design features

- **Mixed-signal circuit integration:** analogue detection and signal-conditioning stages combined with microcontroller-based digital interfaces.
- **Two-layer PCB design:** component placement, front- and back-layer copper routing, vias, and power and ground copper zones.
- **Printed spiral antenna:** custom PCB spiral inductor footprint (L1), with both terminals routed to the detection circuit. Antenna performance remains unvalidated.
- **Power distribution:** routed battery and switch connections, with GND stitching vias and copper bridges to restore ground-plane continuity.
- **Custom component libraries:** project-specific symbols and footprints for the LCD, buzzer, spiral inductor, switches, and connector.
- **Design-rule refinement:** resolved switch-hole clearance violations, silkscreen overlaps, disconnected copper regions, a redundant VCC via, and resistor, capacitor and SOIC footprint-library mismatches; corrected schematic grid alignment, custom courtyards, diode package selection and power-source declarations.
- **Automated verification:** headless ERC, DRC, copper-zone refill, schematic–PCB parity checks, and downloadable diagnostic reports through GitHub Actions.

## Verification status

Latest verified results: **5 December 2026 · KiCad 10.0.8 · design revision `43195b8`**.

| Check | Result |
|---|---:|
| Schematic ERC errors / warnings | 0 / 0 |
| PCB DRC errors / warnings after copper-zone refill | 0 / 0 |
| Unconnected items after refill | 0 |
| Footprint errors | 0 |
| Reported schematic–PCB parity issues | 0 |
| Ignored ERC / DRC checks | 0 / 0 |
| ERC / post-refill DRC exit status | 0 / 0 |

The strict rule audit included previously ignored checks for courtyards, footprint filters, component classification, via alignment, power sources and schematic junctions. The reported findings were resolved without disabling those rules.

The post-refill DRC report is the reference for connectivity because power and ground connections depend on filled copper zones. The source board intentionally omits cached zone-fill polygons. The pre-refill report may therefore report missing connections and return exit status 5; it is retained for diagnostic comparison, not used as the final pass criterion.

## Board specifications

| Property | Design |
|---|---|
| Board outline | 100 × 80 mm, rounded corners |
| Copper layers | 2 |
| Footprints | 37 |
| Routed track segments | 229 |
| Board vias | 22 (excluding plated component holes) |
| Trial spiral antenna | Nominal 50 turns, 41.8 × 41.8 mm |
| Spiral trace width / gap | 0.20 / 0.20 mm |
| Supply footprint | CR2032 holder |

The spiral geometry is a design proposal, not a measured or tuned antenna.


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

## Engineering limitations

The rule checks establish consistency with the configured KiCad checks, not electrical functionality or fabrication readiness. The proposed antenna requires RF analysis and tuning; LCD model compatibility, component ratings, battery current capability, mechanical fit and fabrication constraints need independent review. Firmware and physical prototype testing are not included.

See [Design status](docs/DESIGN-STATUS.md) for the remaining engineering checklist.

## Origin and attribution

This work originated from a PCB layout teaching exercise with starter circuit and component-library materials. This repository documents the resulting student KiCad design and subsequent exploratory modifications, routing and verification work, not an independently developed or manufacturing-verified RFID product. The original laboratory handout is not redistributed here. Confirm permission to redistribute any course or third-party source materials before public publication.
