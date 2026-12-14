# HarnessLab user manual

[English home](../README.md) · [Svensk handbok](manual.md) · [Open the app](https://harnesslab.app/)

1. [Get started](#get-started)
2. [Draw and dimension the harness](#draw-and-dimension-the-harness)
3. [Add and trace wires](#add-and-trace-wires)
4. [Keep the drawing readable](#keep-the-drawing-readable)
5. [Save and move projects](#save-and-move-projects)
6. [Export for manufacturing](#export-for-manufacturing)
7. [Mobile, language, and shortcuts](#mobile-language-and-shortcuts)
8. [Troubleshooting](#troubleshooting)

## Get started

Open the app and choose **Open demo loom (200 wires)** to explore a temporary example without signing in. The demo is not autosaved. Choose **Continue locally** to start working without an account, or sign in to work on an invited cloud project. Set the project name and revision in project properties so they appear in the PDF.

## Draw and dimension the harness

1. Choose **Draw harness**. Place points and connect them with segments. Select a segment to enter its real length in millimetres.
2. To create a branch, select a segment, choose **Draw harness**, and click where the branch should end. On a computer you can also right-click and choose **Add branch**.
3. In the dimension dialog, choose which end to measure from, then enter the distance to the junction and the branch length. The two parts of the original segment retain its total length. One Undo removes the entire branch.

> [!IMPORTANT]
> The drawing is schematic. Moving a point does not change the segment's real length. Edit the dimension, not the point position, when the real measurement changes.

## Add and trace wires

Choose **Wires → Add wire**. Enter the start and end points, ID, colour, cross-section, and cutting allowance. On a computer, Ctrl/⌘-click two points before opening the form to prefill the endpoints.

- Select a **wire** to highlight its full route.
- Select a **segment** to see the wires that pass through it.
- Select a **point or information card** to see wires that start or end there. In Select mode, click empty canvas to clear the filter.

The cut length is the shortest connected route measured along the segments, plus the wire's cutting allowance. Example: 450 mm + 300 mm of segments + 100 mm allowance = **850 mm**. If the harness has a loop, check the highlighted route: the app chooses the shortest one using the entered lengths.

## Keep the drawing readable

- **View → Customize cards:** Choose fields, field order, density, and wire order. The preview updates immediately; the changes are applied when you save.
- **Customize this card:** Override a single point's information card without affecting others. You can restore the project defaults for that card.
- **View → Arrange drawing:** Compare **Before** with **Suggested** and select **Apply layout** if it is clearer. This moves points and cards without changing lengths, wires, or connections. In dense drawings, move individual cards by hand if needed.

## Save and move projects

| Mode | Where is the project? | How to move it |
| --- | --- | --- |
| **Local** | In the browser you used to draw it. No account is needed. | **File → Save project file (.hlab)**, then open the file on the other device. |
| **Online** | Private to your account. Registration requires an invitation and email confirmation. | Sign in on the other device and open the project from **My projects**. |

With a local harness open, choose **File → Save to cloud**. You can also choose **Save to cloud** from its **⋯** menu in **My projects**. Sign in if prompted. When you save from the editor, the original stays on your device and you continue editing the cloud copy, which autosaves from then on. To download an online project, use its **⋯ → Project file (.hlab)** action.

### Organize harnesses in folders

Create a **New folder** in My projects. Local and online folders are separate. Choose **⋯ → Move to folder** on a harness to organize it. Deleting a folder keeps the harnesses and moves them out of the folder.

Online projects autosave about **1.5 seconds after your last change**. Wait for **Saved online** before closing the app or switching devices. If the connection drops, the latest edits are kept in a local recovery copy on that device. Reopen the project there to try syncing again. If there is a conflict, use **File → Save as local copy** to keep both versions and compare them.

> [!TIP]
> Export a `.hlab` file at important revisions. PDF and CSV are manufacturing outputs, not editable project backups.

## Export for manufacturing

| Format | Includes | Best for |
| --- | --- | --- |
| **PDF** | A4 or A3 drawing in portrait or landscape, with numbered pages and a cut list on separate sheets. | Assembly, review, and printing. |
| **CSV** | Cut list with wire ID, from/to, colour, cross-section, and cut length. | Spreadsheets or further processing. |
| **.hlab** | The complete editable project. | Backup, sharing, and further editing. |

Choose **File → PDF / print** and set the paper size, orientation, and visible layers. **PDF card appearance** lets you configure the print cards without altering the drawing view. Choose **Preview / save PDF**, then save the file from your browser's print dialog. **File → Export cut list (CSV)** exports the full project regardless of which segment is selected.

Choose a **Classic** or **Dark** PDF theme independently of the editor theme. Save a reusable export profile to keep the current export settings on this device.

![Earlier example of a PDF drawing with title and revision](../assets/pdf-demo.webp)

*The first sheet shows the drawing. The cut list starts on the next sheet.*

Before building, check the revision, real dimensions, wire routes, and cutting allowances. Fix any disconnected wires before exporting manufacturing documents.

## Mobile, language, and shortcuts

On a phone, drag the floating drawing toolbar by its handle. Use **More tools** to change its direction or reset its position. Portrait and landscape remember their toolbar settings separately. In landscape, panels open over the drawing. Pinch to zoom. On desktop, the menus sit above the drawing. Use the language setting to switch between Swedish and English.

| Action | Desktop |
| --- | --- |
| Draw / select / fit view | D / V / F |
| Pan | Middle mouse button or Space + drag |
| Open file / new project / save | Ctrl/⌘ + O / N / S |
| Undo / redo | Ctrl/⌘ + Z / Ctrl/⌘ + Shift + Z |
| Delete selection | Delete |

## Troubleshooting

- **A local project is missing:** Open the same browser and profile where it was created. If browser data was cleared, open the last exported `.hlab` backup.
- **Changes don't appear on a second device:** Make sure the project is online and the original device shows **Saved online**. Reopen the project on the other device.
- **The confirmation email never arrived:** Check your junk folder and make sure the address matches the invitation. If it still hasn't arrived, ask the person who invited you in a private channel.
- **The PDF preview does not open:** Allow pop-ups for HarnessLab, then try again.
- **The cut length looks wrong:** Check the segment dimensions, cutting allowance, and highlighted route.
- **A wire blocks export:** Check that a continuous chain of segments joins its endpoints.

[Report an issue on GitHub](https://github.com/ZaGOnXx/HarnessLab/issues). Include the app version, device, browser, and steps to reproduce it. Use the demo loom if possible. Do not post passwords, invitation codes, or private project files in public issues.

## New in 0.5.0

- **Edit → History and revisions:** persistent undo/redo with timestamps and change categories. Restore appends a new edit after the newest work, including redo states, and can itself be undone. Up to 100 edits within the journal budget. Named checkpoints are separate (up to 25 within the project payload budget) and are never pruned with ordinary history.
- **File → Materials:** physical segment dimensions determine cable/harness lengths, quantities by colour/cross-section and cables per segment. Allowance and purchasing waste are separate. Select sleeve/conduit per segment. Export separate CSV/PDF or include material sheets in PDF settings.
- **File → Production:** digital cut list with search/filter/sort/group, progress and checkoffs. Select a cable to show its route. Status is separate from construction data and tied to the manufacturing revision; changed cable dimensions create a fresh checklist.
- **File → Share project**, or the project action menu: owners grant registered accounts editor/manufacturer/viewer access and can change or revoke permissions. The database enforces permissions. Concurrent design updates cause a conflict instead of silent overwrite; the device recovery copy is retained.
- Consistent project metadata and sorting by modification date/name/status. Signed-in work uses cloud projects and reopens the latest project. Local projects belong to guest mode. Existing 56 px mobile navigation and iOS safe-area behaviour are retained.


## Point and wire numbering (from 0.5.10)

N means Node, E means Edge (segment), and W means Wire. New points, segments and automatic wire marks use separate number sequences. Existing names and identifiers are not renumbered. Reserved point names are skipped. A wire's internal UUID is independent of its visible mark.
