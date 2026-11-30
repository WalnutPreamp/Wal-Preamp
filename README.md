# Wal Mk II bass preamp: reverse-engineering notes

Schematics, a breadboard build and a parts list for the two-board Wal Mk II bass preamp, traced from a 2007 instrument. Shared for repair and study.

**Status, 30 November 2026:** work in progress. Both boards have been traced and rung out with a meter. The two-breadboard version has been built and its wiring checked against the build sheet, but it has not yet been powered. Nothing here has been tested, and every predicted figure is calculated, not measured.

## Contents

| Folder | What is in it |
|---|---|
| `schematics/` | The KiCad schematic, draft v0.5 (three sheets), and the same circuit drawn on one sheet (PDF and PNG) |
| `breadboard/` | Build sheet v3 for a two-breadboard version, the wiring diagram for each board with every wire numbered (PDF and PNG), the wiring list (CSV) and a photo of the two boards as built |
| `parts/` | The parts list for one set, with supplier links and prices (spreadsheet and PDF) |

## Reading the files

- Reference designators (R1, C1 and so on) follow the KiCad schematic, draft v0.5. The one-sheet drawing uses placement-map numbers (A1, B1 and so on) instead.
- "Fretted" and "fretless" in the drawing notes are the two instruments studied. Folder names in those notes, such as "00 Working files", are working files that are not in this repository.
- The breadboard build has no transformer, and its first build uses fixed resistors in place of the pots, with ordinary pots to follow. Its parts list differs from the main one, and the build sheet says where.
- Hole names in the breadboard files follow an 830-point breadboard printed 63 to 1 from left to right, with row a at the top. Wire numbers (W1, W2 and so on) are the same in the diagrams, the build sheet and the wiring list, and each board has its own set.
- The original board carries an OEP A262A5E transformer, which is not on sale and has no published data. The parts list uses the A262A3E in its place.
- Prices and stock were read on 23 and 24 November 2026 and will change.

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
