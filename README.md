# Wal Mk II bass preamp: reverse-engineering notes

Schematics, a breadboard build, measurements of that build and a parts list for the two-board Wal Mk II bass preamp, traced from a 2007 instrument. Shared for repair and study.

**Status, 11 December 2026:** work in progress. Both boards have been traced and rung out with a meter. The two-breadboard version has been built, powered and measured with an audio analyser on 1 and 4 December. Each stage measured agrees with the figure calculated from the trace, mostly within 0.5 dB up to about 5 kHz. One figure differs: the bridge filter's low-end lift measures about +4 dB at 35 Hz against +5.9 dB calculated, and the cause is still to be checked. The measurements are of a breadboard copy fitted with new-old-stock TAB1043s, not of the original preamp, which has not been swept. They check the calculations. They do not confirm the trace.

## Contents

| Folder | What is in it |
|---|---|
| `schematics/` | The KiCad schematic, draft v0.5 as updated on 3 December (three sheets), the same circuit drawn on one sheet (PDF and PNG), and a comparison of the traced component values with the Kinkh and Dario schematics |
| `breadboard/` | Build sheet v3 for a two-breadboard version, the wiring diagram for each board with every wire numbered (PDF and PNG), the wiring list (CSV) and a photo of the two boards as built |
| `measurements/` | Five charts of the breadboard build measured against the calculations, with a note on how they were made and what they do not show |
| `parts/` | The parts list for one set, with supplier links and prices (spreadsheet and PDF), and a later plan for the fixed resistors (spreadsheet and PDF) |

## Reading the files

- Reference designators (R1, C1 and so on) follow the KiCad schematic, draft v0.5. The one-sheet drawing uses placement-map numbers (A1, B1 and so on) instead.
- The KiCad schematic was updated on 3 December and still carries the label draft v0.5. It differs from the drawing of 20 November in two places: how the pins of the volume push/pull switch are connected, and which pins of the four trimmers and the bridge filter pot are used. No component value has changed, and no other connection. The one-sheet drawing does not show those pins and is unchanged.
- "Fretted" and "fretless" in the drawing notes are the two instruments studied. Folder names in those notes, such as "00 Working files", are working files that are not in this repository.
- The breadboard build has no transformer, and it was built and measured with fixed resistors and wire links in place of the pots and switches. Its parts list differs from the main one, and the build sheet says where.
- Hole names in the breadboard files follow an 830-point breadboard printed 63 to 1 from left to right, with row a at the top. Wire numbers (W1, W2 and so on) are the same in the diagrams, the build sheet and the wiring list, and each board has its own set.
- In the measurement charts, lines are calculated and dots are measured. The bridge curves include two values fitted to the bridge measurements. The note in `measurements/` explains.
- The original board carries an OEP A262A5E transformer, which is not on sale and has no published data. The parts list uses the A262A3E in its place.
- The resistor plan of 5 December covers the 55 fixed resistors and replaces the resistor lines of the parts list for a build on the original board layout. The resistor named in the parts list has a body 2.3 mm across, and the closest pair of standing resistors on the board is 2.37 mm apart.
- Prices and stock in the parts list were read on 23 and 24 November 2026, and those in the resistor plan on 4 and 5 December 2026. They will have changed.

## Changes

- **11 December 2026:** status updated after the breadboard was powered and measured. `measurements/` added. KiCad schematic replaced with the drawing as updated on 3 December. Resistor plan added to `parts/`. The comparison of component values moved from the top level into `schematics/`.
- **30 November 2026:** breadboard files brought to v3, with every wire numbered, and a tick sheet and photo added.
- **26 November 2026:** first upload.

## Acknowledgements

The schematic notes refer to earlier community traces by Kinkh and Dario.

## Disclaimer

This is an unofficial project and is not affiliated with or endorsed by Wal or Electric Wood. Names and trademarks belong to their owners. The material is offered as is, with no warranty that it is correct or fit for any purpose.

## Licence

The documents and drawings in this repository are licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) (CC BY-NC-SA 4.0). The full text is in the `LICENSE` file.

- You may copy, share and adapt them for non-commercial purposes.
- Credit this repository (WalnutPreamp, github.com/WalnutPreamp/Wal-Preamp) and say if you changed anything.
- Share adapted versions under the same licence.

As an additional permission, you may use these files when diagnosing and repairing instruments, including repair work you are paid for.

The licence covers the documentation in this repository only. It grants no rights in the Wal name, its trademarks or the original design.
