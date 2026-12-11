# Laser Welding Edge Fillet Process Simulator

**Live app: https://rashidia.github.io/Laser-Welding-Edge-Fillet-Process-Simulator/**

An interactive, browser-only simulator for **edge-fillet laser welding** of **automotive sheet metal**. It turns the factory "Laser welding calculator (Version 1)" Excel sheet into a web app. It is a single HTML file written in plain JavaScript, with no Python, server, build step or internet connection needed.

Companion to the [GMAW Process Window Simulator](https://rashidia.github.io/GMAW-Process-Simulator/) and the [Spot Weld Process Simulator](https://github.com/RashidiA/Spot-Weld-Process-Simulator), and uses the same style of process window, 3D weld lobe and slice views.

## Quick start

1. Easiest: open the live app at <https://rashidia.github.io/Laser-Welding-Edge-Fillet-Process-Simulator/> (no install).
2. Or open `Laser_EdgeFillet_Process_Simulator.html` in any modern browser (Chrome, Edge, Firefox, Safari, phone or desktop).
3. Or host it as a static page (for example GitHub Pages); rename the file to `index.html` if you want it to be the default page.

## Equipment and material (fixed)

| Item | Value |
|---|---|
| Laser | TruDisk 6002, 120-6000 W |
| Wavelength | 1030 nm |
| Beam quality | 8 mm·mrad, M = 4.8 |
| Spot diameter (initial) | 0.6 mm default (adjustable) |
| K · Tm | 45 W/m·K x 1723 |
| Thermal diffusivity κ | 0.9 (as used in the calculator) |
| Joint | Edge fillet on lap joint |
| Material | Automotive sheet metal |

## Model (same as the Excel sheet)

```
d = 0.10618 * ( P / (K * Tm) ) * ( V * b / κ ) ^ -1.2056        [m, divided by 1000 in the sheet to give mm]
b = sqrt( D0^2 + ( 2 * λ * Z * M^2 / D0 )^2 )                    [mm]
```

| Symbol | Meaning |
|---|---|
| d | Penetration depth, mm |
| P | Laser power, W |
| V | Weld speed, m/s (the app uses mm/s) |
| b | Laser beam (spot) diameter at the work, m |
| D0 | Initial spot diameter, mm |
| Z | Defocus in the Z direction, mm (default 0 in the sheet; symmetric in the equation) |
| λ | Wavelength, 1030 nm = 0.00103 mm |
| M | Beam parameter, 4.8 |

**Focus spot size from the optics:** s = 1.27 · M² · λ · f / d (M² = 23, f = 200 mm, d = 10 mm gives 0.602 mm).

**Growth in time** (cross-section animation): D(t) = P · sqrt(t / T).

**Check value:** P = 2700 W, V = 100 mm/s, Z = 1 mm, D0 = 0.6 mm gives **0.3964 mm**, matching the Excel cell.

## Acceptance window (from the calculator notes)

- **Minimum:** 0.30 mm penetration. Below it there is a risk of lack of fusion.
- **Maximum:** 90% of the base (lower) sheet thickness. Above it the weld can break through the bottom surface.
- **Y offset:** up to 0.3 mm from the upper sheet panel's edge. It is shown in the cross-section but is not part of the equation.
- Applicable to **automotive sheet metal only**.

Both limits are sliders so you can match your own procedure.

## Features

| Tab | What it shows |
|---|---|
| **Process window** | Grid of laser power (300-3000 W) by weld speed (25-175 mm/s), or a smooth map with limit lines. Green = acceptable, yellow = too low, red = break-through risk. Click a cell to set the operating point. |
| **3D window** | Three-parameter weld lobe (laser power, weld speed, defocus). The blue surface is the minimum limit, the red surface is the break-through limit, and the lobe lies between them. A slice plane can be fixed at defocus, power or speed and moved with a slider. Beside it is the same slice as a 2D map with labelled contours, a colour bar and a click-to-move crosshair. Drag to rotate, scroll or pinch to zoom. |
| **Weld section** | Animated edge-fillet cross-section: red laser beam converging on the sheet edge, fusion zone that is wide at the top and narrow at depth, min/max lines, Y offset, and a lack-of-fusion or break-through warning. |
| **Slices** | Penetration against power, speed and defocus, plus spot diameter against defocus. |
| **Model & notes** | Formulas, calculator notes and equipment details. |

Other features:

- Live readouts: penetration, % of base thickness, status, final spot diameter, energy per length (J/mm) and the acceptable power and speed ranges.
- **Suggest power** button for the selected speed.
- CSV export and print.
- English and Malay (BM), switched with the EN | BM button.
- Works on phones, with no horizontal scroll.

## Inputs

| Input | Range |
|---|---|
| Laser power | 200-4000 W |
| Weld speed | 20-200 mm/s |
| Defocus (Z) | 0-10 mm |
| Initial spot diameter | 0.2-1.2 mm |
| Lower (base) sheet thickness | 0.4-2.5 mm |
| Upper sheet thickness | 0.4-2.5 mm |
| Y offset | 0-0.3 mm |

## Limitations

- The model is **empirical**, based on the factory calculator. It is valid only for the stated laser, automotive sheet and edge-fillet joint.
- The process-window ranges (power and speed grid) were chosen for this app because the Excel sheet has no grid; adjust them to your factory ranges if needed.
- Only the 2700 W / 100 mm/s / 1 mm defocus case was checked against the Excel cell.
- The fusion-zone shape in the cross-section is schematic. Only penetration depth is calculated.
- This is a **teaching and process-development tool, not a welding procedure specification**. Always confirm settings with test welds and cross-section (macro) inspection.

## Files

| File | Purpose |
|---|---|
| `Laser_EdgeFillet_Process_Simulator.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `README.md` | This document |

## Author

Asari-Rashidi (RashidiA), for teaching and process development.
