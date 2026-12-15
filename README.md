<h1 align="center">E On Vue Xstream - Procedural Landscape and Atmosphere Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-06b6d4?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><i>E On Vue Xstream - terrain modeling, atmosphere rendering, plant ecosystems, landscape generator, scene export</i></p>

<p align="center"><img src="./assets/cover.png" alt="E On Vue Xstream on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://zainabnguyen.github.io/e-on-vue-xstream/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Terrain Constraints panel in the World Builder that snaps sculpted ridges to spline guides exported from the Spline Editor.
* Fixed a crash when the Atmosphere Editor recalculated spectral clouds with three or more cloud layers enabled.
* Improved rendering throughput on terrain-heavy scenes by caching erosion maps between Quick Render passes, cutting preview time by roughly a third.
* Removed the legacy 8-bit preview renderer from the Render Options menu; only the hybrid and path-traced previews remain.
* Updated the plant factory libraries to the 2026 species set, including revised bark shaders for conifers.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | Terrain Constraints panel, erosion map caching, plant library refresh |
| 2026.1.2 | 2025-12-09 | Cloud layer crash fix, corrected spline import units, installer signing |
| 2026.1.1 | 2025-11-04 | Quick Render stability fixes, atmosphere preset thumbnails, startup speedup |
| 2025.4 | 2025-08-21 | Multi-layer atmosphere rework, terrain export to OBJ improvements, plant scaling |
| 2025.3.1 | 2025-06-13 | Water surface fixes, spline editor snapping, shader library updates |

## Core features
​
* Generate procedural terrain from noise, erosion, and spline-driven height masks.
* Build multi-layer atmospheres with volumetric clouds, haze, and time-of-day controls.
* Scatter ecosystems using plant libraries with species-level placement rules and wind animation.
* Sculpt and blend terrains interactively in the World Builder with undo and layer locking.
* Render with a hybrid preview renderer and a path-traced final renderer.
* Export scenes to OBJ, FBX, and VUE formats, including terrain and instance data.
* Use the Spline Editor to draw camera paths, ridge guides, and material boundaries.
* Run Python scripts against the scene graph through the built-in scripting console.

## Migration from previous versions

The 2026 releases change how scene files are stored: `.vue` files now embed plant ecosystem data and atmosphere layers rather than referencing external libraries, so scenes saved in 2025.4 or earlier are converted on first open. The old preview renderer is gone, the plant library folder moved to `%APPDATA%\Vue\Plants2026`, and the atmosphere preset path changed to `Documents\Vue\Atmospheres`.
​
Before upgrading, back up your `Documents\Vue` folder and export any custom plant libraries. Then install 2026.2, run the Atmosphere Import tool from the File menu to pull presets from the old path, and reopen your saved scenes once so the conversion runs. If you kept a 2025.4 install on the same drive, keep the old plant folder until you confirm every scene opens without missing species warnings.

## FAQ
​
### Can I open a 2025.4 scene without re-exporting?
Yes. Scenes saved in 2025.4 or earlier open directly in 2026.2; the first open writes a converted copy and leaves the original untouched.

### Does the plant library refresh change my existing ecosystems?
Existing species references stay assigned, but the conifer bark shaders were replaced. Expect slightly different shading on conifers until you re-apply your material overrides.

### Where did the legacy preview renderer go?
It was removed in 2026.2. The hybrid preview is now the only preview path, and the path-traced renderer remains available for final output.

### Can I share atmosphere presets with artists still on 2025.4?
Presets saved in 2026 format use the new layer schema and will not load in 2025.4. Export them as legacy presets from the Atmosphere Editor before sharing.

## Notes

E On Vue Xstream is a product of E-on Software, and Vue, World Builder, and Plant Factory are trademarks of their respective owners. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. This page is an editorial release reference and is not affiliated with E-on Software.

<!-- m:1073297c36 -->

