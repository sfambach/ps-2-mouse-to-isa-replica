# ISA bracket – PS/2 mouse ISA card (post 15683) – measurements and assumptions

Source: Gerber_3.14 (ISA_card_outline.gbr, ISA_card.drl, silkscreen), VOGONS «Another PS/2 Mouse ISA adapter».

## Measured from Gerber (origin = card top edge, bracket edge at x=105.0)
- Card outline 105.0 × 36.18 mm (bracket side), gold fingers x 0…81.11, bottom edge y = −44.005
- Card mounting holes Ø3.2 at x=100.0 (= 5.0 mm from bracket edge), y = −5.0 and −31.0 (spacing 26.0)
- XS4 Mini-DIN-6: pins Ø0.8 at x 94.42/96.96, shield pegs Ø2.0 at x 100.2–100.63, y −11/−18/−25 → centre y = −18.0
- XS4 silkscreen body 12.0 deep × 14.0 wide, front 0.6 mm behind card edge

## Assumptions (please check on the real part)
1. Lower card hole sits on standard bracket hole 2 = 88.27 mm below bracket top (Keystone/Kiselev); cross-check: «3/4 in overhang» rule gives 87.97 (0.3 mm off).
   → card y maps to bracket x = 57.27 − y; holes at 62.27 / 88.27, XS4 centre at 75.27.
2. Socket axis 6.1 mm above PCB surface – measured on Stefan's photo 13.12. (housing 14.0 wide as scale, housing height ≈13.0). Bracket hole Ø11.5 (plug shell Ø9.5 + clearance).
3. PCB lies on the mounting tabs (tab 1.0 + board 1.6 → component side at 2.6 mm), as in ISA_Bracket_Eth.scad.
4. Screws M3 + nut through card holes Ø3.2 and tab holes Ø3.2.

## Files
- ISA_Bracket_PS2_Mouse.scad / .stl – OpenSCAD model (based on skiselev ISA_Bracket_Eth.scad, CERN-OHL-S v2)
- slotblech-zeichnung.{png,pdf,svg} – 2D drawing, 4 views; generator zeichnung.py (projections in projektionen/)

## License

The bracket is derived from `ISA_Bracket_Eth.scad` by Sergey Kiselev (https://github.com/skiselev/isa8_eth),
licensed under CERN-OHL-S v2. This folder (model, STL, drawing) is therefore CERN-OHL-S v2, unlike the
GPL-3.0 firmware in the rest of the repository.

Rebuild: `openscad -o ISA_Bracket_PS2_Mouse.stl ISA_Bracket_PS2_Mouse.scad`; drawing: OpenSCAD `projection()`
of front/top/end view to SVG, then `python3 zeichnung.py <svg-dir> vorschau-innen.png slotblech-zeichnung`.
