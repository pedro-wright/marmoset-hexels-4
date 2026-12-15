<h1 align="center">Marmoset Hexels 4 - Grid-Based Vector Art for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-6f42c1?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Marmoset Hexels 4 - polygonal tiling, isometric canvas, pixel-perfect grids, vector illustration</i></p>

<p align="center"><img src="./assets/cover.png" alt="Marmoset Hexels 4 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Get Started on Windows</h2>

<p align="center">
  <a href="https://pedro-wright.github.io/marmoset-hexels-4/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Snap to Vertex toggle in the View menu that locks pen strokes to the nearest tiling corner while dragging.
* Fixed a crash when exporting layered projects to PSD with more than 40 artboards.
* Improved canvas redraw speed on large isometric grids by roughly 30 percent during pan and zoom.
* Removed the legacy Tile Mask dialog and folded its options into the Stroke Settings panel.
* Updated the bundled color profile library so exported PNG and TIFF files keep their embedded sRGB tags on Windows 11.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 4.4.2 | 2026-02-18 | Vertex snapping, PSD export fix, faster pan and zoom |
| 4.4.1 | 2026-01-27 | Stroke Settings rework, color profile update, grid presets |
| 4.4.0 | 2025-12-09 | Isometric guides, artboard duplication, SVG import fixes |
| 4.3.6 | 2025-11-04 | Tiling preview, brush lag fix, palette panel resize |
| 4.3.5 | 2025-10-15 | Hotkey editor, Wacom pressure curve, TIFF export fix |

## Core features

* Draw on hexagonal, triangular, diamond, and isometric grids with configurable cell sizes.
* Build polygonal tilings that repeat across the canvas and edit individual tiles as vector shapes.
* Use pixel-perfect isometric canvas controls to align strokes to grid edges without snapping errors.
* Keep artwork resolution-independent through vector strokes and shapes that scale cleanly.
* Export to SVG, PNG, TIFF, and layered PSD while preserving tiling structure.
* Organize projects into artboards and duplicate them to test palette and grid variations.
* Manage palettes in a dockable panel and save custom swatch sets as reusable files.
* Work with pen tablets using pressure, tilt, and eraser input mapped per brush.

## Migration from previous versions

Hexels 4 uses a new `.hx4` project format that stores grid definitions and tiling rules inline; older `.hx3` and `.hexels` files open in a read-only compatibility mode and must be saved as `.hx4` to regain editing on tiling layers. Personal settings moved from `%APPDATA%\Marmoset\Hexels3` to `%APPDATA%\Marmoset\Hexels4`, and the old Tile Mask dialog no longer exists as a separate tool because its controls now live inside Stroke Settings.

To upgrade, keep the previous version installed through the first launch so the importer can run. Accept the prompt to copy palettes, brushes, and hotkeys from the Hexels 3 settings folder, or point the importer at a backup of `%APPDATA%\Marmoset\Hexels3` if you have already removed the old install. After the import finishes, verify your custom palettes appear in the Palette panel before uninstalling version 3.
​
## FAQ

### Can Hexels 4 open my old Hexels 3 projects directly?

Yes. Hexels 3 files open in read-only compatibility mode, and you save them as `.hx4` before editing tiling layers or grid settings on them.

### Do custom palettes and brush presets carry over automatically?

They are copied on first launch from the Hexels 3 settings folder when it is present. If you declined the import, run it again from the Import Settings command in the File menu.

### Which export formats keep the tiling structure editable?

SVG export preserves tiling groups as named vector structures, and layered PSD export keeps each artboard as a separate layer set. PNG and TIFF are flattened raster output.

### Can I run Hexels 4 alongside Hexels 3 on the same machine?

Yes. The two versions use separate settings folders and separate install directories, so you can keep version 3 available while you migrate projects and presets.

## Notes

Marmoset Hexels 4 is developed and published by Marmoset LLC. Windows is a trademark of Microsoft Corporation. Project files, palettes, and presets are stored per user, so keep a backup of your settings folder before major upgrades.

<!-- m:675e92256c -->

