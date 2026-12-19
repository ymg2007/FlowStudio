<div align="center">

<img src="docs/images/logo.svg" alt="FlowStudio 3D Logo" width="112" height="112" />

# WindsimPlus FlowStudio 3D

**A Modern, Zero-Install 3D OpenFOAM CFD Visualization & Cinematic Rendering Studio**

[![Download Latest Release](https://img.shields.io/badge/Download-FlowStudio%20v1.1.1%20(Windows%20x64)-0284c7?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/ymg2007/FlowStudio/releases/latest/download/WindsimPlus.FlowStudio.exe)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-1e293b?style=for-the-badge)](https://github.com/ymg2007/FlowStudio/releases/latest)
[![OpenFOAM](https://img.shields.io/badge/OpenFOAM-v8%20%7C%20v2206--v2606-0f766e?style=for-the-badge)](https://github.com/ymg2007/FlowStudio)
[![Language](https://img.shields.io/badge/UI-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-6366f1?style=for-the-badge)](README_CN.md)

**[English](README.md) | [简体中文](README_CN.md)**

*Skip the clunky post-processing pipeline. Open native OpenFOAM `polyMesh` cases in seconds, explore multi-field slices, surface contours, animated streamlines & vectors, and export 60 fps cinematic fly-through videos — all from a single 47 MB executable.*

<br />

![FlowStudio 3D Hero Preview — Indoor Wall Heat Flux Surface Contour, Multi-Slice & Camera Storyboard](docs/images/hero-surface-storyboard.png)

</div>

---

## Why FlowStudio?

Traditional CFD post-processors like ParaView are powerful, but setting up publication-ready visuals, multi-field overlays, smooth camera fly-throughs, and client-friendly animations often takes dozens of clicks. **FlowStudio 3D** is built specifically for **building wind environment, urban microclimate, HVAC / indoor thermal comfort, and general OpenFOAM CFD engineers** who want both **scientific accuracy** and **studio-grade visual polish** out of the box.

### Key Highlights

- **Zero-Install Single Executable (~47 MB)** — Self-contained Windows x64 `WinExe` with no console window, no runtime installation, and no external folders created on disk. Double-click and go.
- **Native OpenFOAM `polyMesh` & Decomposed Case (`processor0..N-1`) Engine** — Directly reads ASCII, binary, and `.gz` OpenFOAM `polyMesh` and time-step fields — **including parallel decomposed cases (`processor0..N-1`) without running `reconstructPar`!** Automatically welds inter-processor vertices, merges twin `processor` patches into internal faces (zero seam artifacts, zero fake internal walls), and supports ParaView-style `Auto / Reconstructed / Decomposed` switching. Watertight exact polyhedron slicing with `Point-Smooth` / `Cell-Flat` modes and one-click **ParaView `.vtp` export**.
- **Building & Wall Surface Field Contours** — Render physical fields directly on building facades and indoor walls (`Cp`, `p`, `T_C`, `wallHeatFlux`, `yPlus`, `wallShearStress`, `|U|`, etc.) with crisp 90° edges, back-face indoor cutaway mode, and live barycentric hover probing.
- **Multi-Slice Manager (Up to 8 Simultaneous Slices)** — Combine multiple orthogonal X / Y / Z slices in one viewport with independent field, colormap, range, opacity, sharp single-layer isolines, and original polyMesh wireframe edges.
- **Per-Layer Independent Physical Fields (Zero Conflict)** — Inspect `T_C` or `k` on Slice #1, `Yv` on Slice #2, `|U|` on 3D Streamlines, `Cp` on Building Surfaces, and `Vorticity` on 3D Isosurfaces simultaneously. Top-bar categorized search popover handles 15–25+ fields effortlessly, and the bottom **Layer Legend** bar lets you switch active colorbars with a single click.
- **Cinematic 3D Flow Visuals** — GPU-accelerated GLSL comet-tail streamline light pulses with custom 3D seed region gizmo (`Box / Plane / Line` + click-to-pick center), smooth Hermite relay-animated 3D vector glyphs, and Fresnel 3D vortex isosurfaces.
- **Camera Storyboard & One-Click Media Export** — Built-in Centripetal Catmull-Rom camera storyboard with 4 cinematic templates (*Orbit, Fly-Through, Slice Sweep, Vortex Focus*), custom keyframe capture, **high-res PNG snapshot with legend**, and **60 fps WebM video export**.
- **Bilingual UI (English / 简体中文)** — Automatically matches your OS language on first launch, with instant zero-reload **`中 / EN`** switching in the top bar.

---

## Visual Showcase

### Multi-Field Categorized Search & Independent Layer Coloring
Easily manage 15+ fields (velocity, pressure, thermal/moisture `T_C` / `Yv`, turbulence `k` / `omega` / `alphat` / `nut`) without top-bar overflow, while keeping each visualization layer on its own independent physical field and colormap:

![Multi-Field Categorized Search Popover & Heterogeneous Layers](docs/images/multifield-popover.png)

### Building Surface Wind Pressure (`Cp`) & Orthogonal Multi-Slice
Render outdoor wind pressure coefficient (`Cp`) or indoor wall heat flux (`wallHeatFlux`) directly on walls alongside simultaneous orthogonal slices and streamlines:

![Outdoor Twin Towers Surface Cp Contour & Multi-Slice](docs/images/urban-surface-cp-multislice.png)

### Native Decomposed Case Support (`processor0..N-1`, No `reconstructPar` Needed)
Directly load parallel OpenFOAM runs in `Auto` or `Decomposed` mode — even unreconstructed intermediate time steps (e.g., `t = 1300` across 4 processors) render seamlessly across partition boundaries with zero seam lines and one-click switching between Decomposed and Reconstructed modes:

![Native 4-Processor Decomposed Case Seamless Slicing & Wall Heat Flux](docs/images/decomposed-4procs.png)

### Quick Local Case Opening, Case Type Switcher & Recent History
Choose `Auto / Reconstructed / Decomposed` when opening local OpenFOAM cases or reopen recent cases in one click:

![Open Local OpenFOAM Case Modal & Recent Cases](docs/images/open-case-modal.png)

---

## Quick Start

### 1. Download
Download the standalone Windows executable directly from GitHub Releases:

👉 **[Download `WindsimPlus.FlowStudio.exe` (Latest Release)](https://github.com/ymg2007/FlowStudio/releases/latest/download/WindsimPlus.FlowStudio.exe)**

> **System Requirements**: Windows 10 / 11 (64-bit) with WebGL2-capable GPU and Microsoft Edge or Google Chrome installed (used automatically in frameless `--app` mode). No .NET runtime or ParaView installation required.

> **Windows SmartScreen Note**: Since this free community preview executable is not EV code-signed yet, Windows Defender SmartScreen may display a standard *"Windows protected your PC"* prompt on first run. Click **"More info" → "Run anyway"**, and optionally verify the SHA-256 checksum below.

### 2. Run
- **Double-click** `WindsimPlus.FlowStudio.exe` — launches directly into a clean app window with two built-in 3D demo cases (*Urban Twin-Towers Wind* & *Atrium Thermal Plume*) so you can explore right away.
- Click **`📁 Open Case`** in the top bar and paste the absolute path to any local OpenFOAM case folder containing `constant/polyMesh` and at least one time-step directory (e.g., `100/`, `500/`, `800/`).
- Closing the FlowStudio window automatically shuts down the local backend cleanly in the background.

### 3. Optional Command-Line Launch
```powershell
# Launch directly into a specific OpenFOAM case in English
.\WindsimPlus.FlowStudio.exe --case "F:\OpenFOAM\my_case" --lang en

# Force loading parallel processor0..N-1 directories without reconstructPar
.\WindsimPlus.FlowStudio.exe --case "F:\OpenFOAM\parallel_case" --decomposed --lang en

# Launch in Simplified Chinese on a custom port
.\WindsimPlus.FlowStudio.exe --port 5200 --lang zh
```

---

## Supported OpenFOAM Data

| Category | Supported Formats & Fields |
| :--- | :--- |
| **OpenFOAM Versions** | OpenFOAM 8 (blueCFD-Core), OpenFOAM.org v9–v12, ESI OpenFOAM v2006–v2606 |
| **Case Types** | Reconstructed cases & **Decomposed parallel cases (`processor0..N-1`)** with or without `*ProcAddressing` |
| **Mesh & Field Formats** | `ascii`, `binary` (`float32` / `float64`), and `.gz` compressed `polyMesh` & time-step files |
| **Volume Fields** | `U` (auto-derives `|U|`, `Ux`, `Uy`, `Uz`, `Vorticity`, `WindSpeedRatio`), `p`, `p_rgh`, `T` (auto-derives `T_C`), `k`, `omega`, `epsilon`, `nut`, `alphat`, `Yv`, `H2O`, `RH`, `age`, `CO2`, `PMV`, `PPD`, and arbitrary custom `volScalarField`s |
| **Surface / Wall Fields** | `Cp` (auto-derived wind pressure coefficient), `wallHeatFlux`, `yPlus`, `wallShearStress`, `T_C`, `p`, `|U|`, and boundary-only fields |
| **Exports** | ParaView VTK XML PolyData (`.vtp`), High-Resolution PNG with Legend, 60 fps WebM Video |

---

## Viewport Controls & Shortcuts

| Action | Control |
| :--- | :--- |
| **Orbit / Rotate** | Left Mouse Drag (`LMB`) |
| **Pan (Screen Space)** | Right Mouse Drag (`RMB`) or Middle Mouse Drag (`MMB`) |
| **Zoom to Cursor** | Mouse Scroll Wheel |
| **Live 3D Field Probe** | Hover over any slice or building surface contour |
| **Toggle HUD Panels** | Press `H` (great for clean screenshots & recordings) |
| **Cancel Seed Pick / Close Popover** | Press `Esc` |

---

## Release Verification (v1.1.1)

| File | Size | SHA-256 |
| :--- | ---: | :--- |
| `WindsimPlus.FlowStudio.exe` | 49,582,128 bytes (47.3 MB) | `af4ebd504a25d6874632b484dfde6cfe5e206561b2fe1cd67b5ca59f7a59c9d5` |

Verify on Windows PowerShell:
```powershell
certutil -hashfile .\WindsimPlus.FlowStudio.exe SHA256
```

---

## Feedback & Community

Thank you to everyone from LinkedIn and the OpenFOAM / building simulation community who liked, commented, and encouraged sharing this build!

- Found a bug with a specific OpenFOAM mesh or field format? Please **[Open an Issue](https://github.com/ymg2007/FlowStudio/issues)** with your OpenFOAM version and case structure.
- Have feature ideas (e.g., transient particle advection, custom report templates, Linux/macOS builds, ISO/ASHRAE comfort overlays)? Share them in Issues or reach out on LinkedIn!

---

## License

This repository distributes free preview binaries and documentation of **WindsimPlus FlowStudio 3D**. See [LICENSE](LICENSE) for full terms.
