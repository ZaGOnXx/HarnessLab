<!-- Public product overview. See docs/ for the full manual. -->

![HarnessLab, with a dimensioned wiring harness as the banner motif](assets/harnesslab.svg)

# From wiring harness to manufacturing documents

Draw a harness, enter real measurements, and produce a cut list from the same project. Rearrange the drawing to make it easier to read without changing a single cut length.

**[Open HarnessLab ↗](https://harnesslab.zagonxx.workers.dev/)** · [Read the manual](docs/manual.en.md) · [Svenska](README.md)

![HarnessLab with the 50-wire demo open: dimensioned branches, wire cards, and the wire panel](assets/editor-demo.webp)

*The app includes a 50-wire demo. Open it without an account and edit your own copy.*

## What you can do

**Draw and dimension.** Place points, segments, and branches. Enter the real lengths in millimetres independently of the drawing layout.

**Trace each wire.** Select a wire to see its full route, or a segment to see which wires pass through it. Choose what information appears on the wire cards.

**Hand off a drawing ready to build from.** Export a dimensioned PDF with the cut list on separate sheets, a CSV for spreadsheets, or the complete editable project as a `.hlab` file.

## Try it in a minute

1. **[Open the app](https://harnesslab.zagonxx.workers.dev/)** and choose **Open demo loom (50 wires)**.
2. Select a wire from the list to trace its route through the harness.
3. Open **PDF / print** to see how the drawing and cut list are laid out on separate sheets.

You can **work locally without an account**. With an invitation, you can also save **private online projects** and continue on another device.

## Documentation

- **[User manual](docs/manual.en.md):** drawing, dimensions, wires, saving, export, and troubleshooting.
- **[Release notes](CHANGELOG.md):** what has changed in the app.
- **[Report an issue](https://github.com/ZaGOnXx/HarnessLab/issues):** use the demo loom if you need to show how to reproduce a problem.

*This public repository contains product information and documentation, not the application source code.*

## New in 0.5.0

- **Edit → History and revisions:** persistent undo/redo with timestamps and change categories. Restore appends a new edit after the newest work, including redo states, and can itself be undone. Up to 100 edits within the journal budget. Named checkpoints are separate (up to 25 within the project payload budget) and are never pruned with ordinary history.
- **File → Materials:** physical segment dimensions determine cable/harness lengths, quantities by colour/cross-section and cables per segment. Allowance and purchasing waste are separate. Select sleeve/conduit per segment. Export separate CSV/PDF or include material sheets in PDF settings.
- **File → Production:** digital cut list with search/filter/sort/group, progress and checkoffs. Select a cable to show its route. Status is separate from construction data and tied to the manufacturing revision; changed cable dimensions create a fresh checklist.
- **File → Share project**, or the project action menu: owners grant registered accounts editor/manufacturer/viewer access and can change or revoke permissions. The database enforces permissions. Concurrent design updates cause a conflict instead of silent overwrite; the device recovery copy is retained.
- Consistent project metadata and sorting by modification date/name/status. Signed-in work uses cloud projects and reopens the latest project. Local projects belong to guest mode. Existing 56 px mobile navigation and iOS safe-area behaviour are retained.


## Point and wire numbering (from 0.5.10)

N means Node, E means Edge (segment), and W means Wire. New points, segments and automatic wire marks use separate number sequences. Existing names and identifiers are not renumbered. Reserved point names are skipped. A wire's internal UUID is independent of its visible mark.


## New in 0.5.43

- Safer guest recovery: isolate damaged project entries, retain valid designs, and download original backups or restore separate copies.
- Invalid historical states cannot replace the construction through Undo/Redo.
- Failed cloud saves remain pending and retry with bounded backoff. Logout and project switches do not silently continue after a failed final save.
- Improved touch activation after panning, two-line project names and a compact tablet menubar. Existing 56 px mobile navigation and iOS safe-area behaviour are retained.
- 49 model tests, 174 browser workflows and the production build passed locally. Physical iPhone/PWA verification remains a device check.

PDF export is a locally generated vector file. The in-app preview displays that same file with bounded memory; its display buffer does not change the PDF file quality.
