# Engineering status and verification checklist

**Status: KiCad design draft; not electrically or mechanically verified.** This is not a fabrication-ready package. It was assembled for documentation and further technical review without access to a local KiCad installation.

## Completed in file-level drafting

- Carried forward the latest selected original schematic and PCB drawing.
- Added a proposed `Passives:COIL` copper spiral footprint to the library, schematic L1 association and board draft.
- Repositioned battery holder BT1 to make nominal room for the coil.
- Kept the library tables and original component symbols/footprints in project-relative folders.
- Removed old BT1 positive copper segments from the superseded position; copper zones require refill.

## Outstanding before claiming the PCB is working

1. **Complete missing connections:** battery `BT1` positive to `SW1` pin 2, `BT1` negative to ground; coil `L1` pad 1 to `R1` pin 2 and pad 2 to `/RFOUT`. Route correctly across layers and avoid signal traces beneath the antenna.
2. **Refill copper zones:** ensure ground and power fills do not interfere with the antenna on either copper layer, with appropriate keepouts.
3. **Run schematic electrical rule check (ERC)**, address findings and confirm all symbol, pin, footprint and net mappings.
4. **Run PCB DRC with schematic parity**, correct overlaps, clearances, missing pads and all unconnected nets. The custom copper spiral includes a net-tie declaration; verify DRC recognises the intended electrical topology.
5. **Confirm the LCD exact model:** the symbol and selected footprint naming are not an exact part-number match. Check manufacturer datasheet, mechanical pitch, pinout and component orientation.
6. **Verify antenna electrical design:** coil geometry, inductance, resistance, RF response, resonance with associated capacitors, and manufacturing capability.
7. **Check board-level mechanical clearance** against the battery holder, LCD, mounting holes and board outline.
8. **Firmware and hardware verification:** no firmware implementation or physical RFID performance testing has been supplied with this package. Validate separately if making functional claims.

## KiCad-free checking through GitHub Actions

1. Upload the complete repository with `.github/workflows/kicad-checks.yml`.
2. On GitHub, select **Actions → KiCad Design Checks → Run workflow**.
3. Open the workflow run and download the `kicad-design-reports` artifact.
4. Inspect `erc.txt` and `drc.txt` and correct failures before attempting fabrication. Reports are generated even when the checks report violations, assuming installation and export succeed.

The workflow **checks** the design but does not automatically draw new routes, tune the antenna, or validate electrical performance. Actual KiCad command-line software runs on GitHub's Linux runner, not on your computer.

## Original design variants

Two different pre-coil PCB files were uploaded in the conversation. The current draft builds from the version with 201 pre-existing track segments before battery traces were removed. The alternate board had different copper routing/zones; it was not automatically merged. Preserve your original files separately as backups outside the published repository.
