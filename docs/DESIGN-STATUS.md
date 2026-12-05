# Engineering status and verification checklist

**Status: fully routed, ERC and post-refill DRC clean; physical functionality and fabrication readiness not validated.**

## Verified design-rule results

Design revision `43195b805d13b402da51102b281fe3db91b11e60`, 5 December 2026, KiCad 10.0.8, GitHub Actions reports.

| Check | Result |
|---|---:|
| ERC errors / warnings | 0 / 0 |
| Post-refill DRC violations | 0 |
| Unconnected items | 0 |
| Footprint errors | 0 |
| Reported schematic–PCB parity issues | 0 |
| Ignored checks (ERC / DRC) | 0 / 0 |
| ERC / post-refill DRC exit status | 0 / 0 |
| Pre-refill DRC exit status | 5 (diagnostic only) |

The saved-fill diagnostic returned status 0, produced eight filled polygons from a source containing none, and restored the original board. The workflow runs DRC with `--schematic-parity`. The project contains empty ERC and DRC exclusion lists. These results are from the supplied CI reports, not an independent new KiCad run.

## Completed design work

- [x] Route antenna and battery connections; restore power and ground continuity using tracks, vias and filled zones.
- [x] Resolve switch clearance, silkscreen, dangling via and footprint-library issues.
- [x] Correct schematic wire endpoints, off-grid pins and symbol-library mismatches.
- [x] Enable previously ignored rule checks and resolve their reported warnings: custom courtyards, LCD classification, reset via alignment, diode footprint compatibility, power declarations and four-way junctions.
- [x] Obtain clean ERC and post-refill DRC reports with no ignored checks.

## Outstanding engineering validation

- [ ] **Antenna and RF design:** L1 is a proposed 50-turn nominal 41.8 mm square spiral with 0.20 mm traces and gaps. Verify inductance, DC resistance, parasitic capacitance, self-resonance, operating frequency, tuning capacitance and sensitivity. Review nearby copper, return paths and the need for keepouts; the source has VCC and GND zones but no explicit antenna keepout. The custom footprint declares a net tie between its two terminals to represent the continuous copper winding; verify the physical winding and terminal topology independently.
- [ ] **LCD compatibility:** the schematic uses `Opto:NHD-C0216CZ-FSW-FBW-3V3`, whereas the footprint is `Opto:NHD-C0216CiZ-FN-FBW-3V`. Confirm the actual purchased model, pinout, pitch, supply and interface before fabrication.
- [ ] **Power budget:** assess the CR2032 holder and intended cell against MCU, LCD, analogue stage and buzzer consumption, including peak loads, voltage sag and operating life. Check MCU operating frequency against supply voltage. The PWR_FLAG symbols declare driven nets for ERC; they do not demonstrate sufficient power or current.
- [ ] **Analogue circuit:** review MCP601 operating conditions, virtual-ground divider impedance/loading and decoupling. Verify 1N4148W reverse voltage, forward characteristics and suitability for the detection stage. Confirm unspecified component values (including C1A1) and prepare a verified BOM.
- [ ] **Mechanical and fabrication review:** check actual component envelopes, board outline, battery access, mounting, soldering clearances, copper weight, stackup and manufacturer limits. The new courtyards are derived from footprint geometry, not independently confirmed manufacturer dimensions. Refill zones before manufacturing export and inspect Gerber and drill files.
- [ ] **Firmware and prototype:** develop and validate firmware, assemble a prototype, measure supply and reference voltages, test detection response and verify LCD/buzzer behavior. No physical performance evidence is included.

## Repeat verification

Run **Actions → KiCad Design Checks → Run workflow** and download the `kicad-design-reports` artifact. Review `erc.txt`, `drc.txt`, `drc-saved-fill.txt`, `status.txt` and `filled-zone-diagnostic-status.txt`. The pre-refill DRC is diagnostic only because the source does not store cached copper-fill polygons. Recompute fills before evaluating connectivity.

The workflow runs real KiCad on a Linux runner; it does not tune the antenna, validate component selection or prove the assembled circuit works. Keep original teaching files and alternate board versions as separate backups and verify redistribution permissions.
