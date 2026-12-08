# HarnessLab

[Svenska](README.md) · **English**

**Draw the harness. Get the drawings and cut list to build it.**

HarnessLab is a web app for designing wiring harnesses, tracking wires, and preparing drawings and cut lists. It works on desktop, tablet, and mobile.

**[Open HarnessLab](https://harnesslab.zagonxx.workers.dev/)** · [Release notes](CHANGELOG.md)

## From drawing to cut list

| Feature | What it does |
| --- | --- |
| **Draw and dimension** | Add points, segments, and branches with real dimensions in millimetres. Move points in the drawing without changing cut lengths. |
| **Trace wires** | Set the wire ID, from/to points, colour, cross-section, and cutting allowance. Select a wire to trace its route or a segment to see which wires pass through it. |
| **Keep drawings readable** | Choose what wire cards display. Preview an automatic layout without changing the physical dimensions of the harness. |
| **Export for the workshop** | Create an A4 or A3 PDF with the cut list on separate sheets, or export the cut list as CSV. Save the complete harness as a `.hlab` project file. |

## Get started

1. **[Open the app](https://harnesslab.zagonxx.workers.dev/)**. Work locally without an account or open the 50-wire demo.
2. Draw your harness, enter real segment lengths, and add wires between points.
3. Check wire routes and preview the manufacturing drawing before exporting.

### Where projects are saved

- **Local:** Projects autosave in your current browser. Export a `.hlab` file to back up a project or move it to another device.
- **Online:** An invite-only account lets you save private online projects and open them on other devices. Wait for **Saved online** before switching devices.

The app is available in Swedish and English. To switch, go to **Settings → Language**.

## About this repository

This repository contains public documentation and release notes, not the application source code. Found an issue? [Report it on GitHub](https://github.com/ZaGOnXx/HarnessLab/issues).
